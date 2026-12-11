---
title: "PortSwigger 04. 웹 캐시 기만 — 캐시 서버 정규화로 캐시 속이기"
date: 2026-12-10T20:30:00+09:00
weight: 4
tags: ["hacking", "ethical-hacking", "web-security", "web-cache-deception", "portswigger"]
summary: "[PortSwigger 공식 실습장 전용] 앞 편과 역할이 뒤바뀐다. 이번엔 캐시가 정규화하고 원본은 안 한다. 원본이 구분자로 쓰는 %23(#)과 캐시가 푸는 %2f%2e%2e%2f 를 조합해 /my-account%23%2f%2e%2e%2fresources 로 개인 페이지를 /resources 정적 파일인 척 캐시에 심는다. 직접 풀어 carlos API 키를 탈취한 기록."
image: "./images/hack35-wcd-cache-normalization.svg"
draft: false
---
> **PortSwigger 웹 보안 아카데미** | 난이도 ★★★★☆ | 예상 소요 1.5 ~ 2시간

> ⚠️ **실습 전 반드시 읽을 것**
>
> 이 글의 모든 테스트는 **PortSwigger Web Security Academy의 공식 실습장**에서만 진행했습니다. 이곳은 의도적으로 취약하게 만든 연습용 대상입니다. 허가 없이 타인의 사이트에 같은 기법을 시도하면 **정보통신망법 등으로 처벌**될 수 있습니다. 오늘의 목적은 **내 서비스에서 같은 캐시 설정 실수를 하지 않고, 일어나면 알아채는 것**입니다.

실습 랩: [Exploiting cache server normalization for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-cache-server-normalization)

개념 정리: [Web cache deception 주제](https://portswigger.net/web-security/web-cache-deception)

## 🎯 오늘의 목표

- **캐시가 정규화하고 원본이 안 하는** 반대 상황을 이해한다
- 원본이 쓰는 **구분자**와 캐시가 푸는 **점 세그먼트**를 조합하는 법을 안다
- `/my-account%23%2f%2e%2e%2fresources` 가 왜 통하는지 단계별로 설명할 수 있다
- 앞 편(원본 정규화)과 **역할이 뒤바뀐** 점을 구분할 수 있다
- 캐시·원본의 경로 해석 일치로 **막는 법**을 안다

---

## 1. 이 랩의 위치 — 앞 편(원본 정규화)과 뭐가 다른가

앞 편([PortSwigger 03, 원본 정규화](../hack34-web-cache-deception-normalization/))에서는 **원본 서버가** `..%2f`를 풀고, 캐시는 안 풀었습니다. 그래서 캐시가 `/resources`로 착각하게 만들었죠.

이번엔 **정반대**입니다. **캐시가** `..%2f`를 풀고, 원본은 안 풉니다. 대신 원본이 쓰는 **구분자**를 함께 끼워 넣어야 합니다.

| | 03 (원본 정규화) | 04 (캐시 정규화) |
|---|---|---|
| 정규화하는 쪽 | **원본 서버** | **캐시** |
| payload | `/resources/..%2fmy-account` | `/my-account%23%2f%2e%2e%2fresources` |
| 추가로 필요한 것 | 없음 | **원본 구분자**(여기선 `%23`=#) |
| 원본이 보는 것 | `/my-account` | `/my-account` (# 에서 자름) |
| 캐시가 보는 것 | `/resources`(안 풂) | `/resources`(정규화) |

> 💡 캐시만 정규화하면 payload는 `/my-account%2f%2e%2e%2fresources`가 되는데, 이러면 원본도 그대로 받아 에러가 납니다. 그래서 **원본이 잘라낼 구분자**를 하나 더 끼워야 합니다.

---

## 2. 원리 — 역할이 뒤바뀐 정규화

![캐시 서버 정규화 악용 개념도 — 캐시는 정규화해 /resources 로 저장, 원본은 %23(#)에서 잘라 /my-account 반환](./images/hack35-wcd-cache-normalization.svg)

payload: `/my-account%23%2f%2e%2e%2fresources`

**캐시(앞단)** — 정규화한다. 단 `%23`은 안 푼다.

```
/my-account%23%2f%2e%2e%2fresources
  → %2f%2e%2e%2f 디코딩 → /my-account%23/../resources
  → ../ 해석 → /resources   (정적 디렉터리 규칙 → 저장)
```

**원본 서버(뒷단)** — 정규화 안 한다. `%23`(#)을 구분자로 쓴다.

```
/my-account%23%2f%2e%2e%2fresources
  → %23 을 # 로 디코딩 → /my-account#/../resources
  → # 에서 잘라냄 → /my-account   (개인 계정 페이지, API 키 포함)
```

즉 **캐시는 `/resources` 정적 파일로 저장**하는데, 그 내용은 **원본이 준 개인 페이지**입니다. 이 해석 차이가 전부입니다.

---

## 3. 재현 단계 (직접 수행)

fetch로 직접 확인하며 풀었습니다. Burp Repeater로도 동일합니다.

**(1) 원본이 쓰는 구분자 찾기**
`/my-account` 뒤에 문자를 하나씩 붙여(쿠키 없이) 상태코드를 봅니다. `;` `.` `,` 등은 404, **`%23`(#)만 리다이렉트**(=`/my-account`로 처리)됐습니다. 원본이 `%23`을 구분자로 쓴다는 뜻입니다.

![증거 — %23만 구분자로 동작하고, payload를 쿠키 없이 요청하니 X-Cache hit 으로 계정 페이지가 온다](./images/hack35-wcd-evidence.svg)

**(2) payload 조립 + 캐시 적중 확인**

```
/my-account%23%2f%2e%2e%2fresources
```

로그인 상태로 접속해 캐시에 심은 뒤, **쿠키 없이** 같은 URL을 요청하니 `X-Cache: hit` + 계정 페이지(API 키 포함)가 왔습니다. 공격이 성립합니다.

**(3) 피해자 유인 (캐시 버스터 필수)**
exploit server Body에 넣고 Deliver exploit to victim:

```html
<script>document.location="https://LAB-ID.web-security-academy.net/my-account%23%2f%2e%2e%2fresources?victim=1"</script>
```

carlos가 열면 그의 페이지가 그 URL(쿼리 포함)로 캐시에 저장됩니다.

**(4) 탈취 + 제출**
같은 URL을 **쿠키 없이** 열어 carlos 응답을 꺼내 제출합니다. `max-age=30`이라 전달 직후 빠르게 움직여야 하고, 꺼내기와 제출을 한 번에 처리했습니다. 서버가 `{"correct":true}`를 반환해 해결했습니다.

> ⚠️ 흔한 실수: 공격자가 그 URL을 **먼저** 열면 자기 페이지가 캐시돼, carlos가 열어도 자기 걸 받습니다. 그래서 피해자마다 **새 캐시 버스터 값**을 쓰고, carlos 전달을 먼저 한 뒤 꺼냅니다.

---

## 4. 탐지 (개발·운영자 관점)

- 경로에 **구분자 + 인코딩된 역참조**가 섞인 요청을 찾습니다: `%23`, `#`, 그리고 `%2f%2e%2e%2f`.
- 정적 디렉터리로 끝나지만(`...resources`) 앞에 개인 엔드포인트와 구분자가 있는 요청에 `X-Cache: hit`가 찍히면 위험 신호입니다.

```
# 예: 로그에서 의심 패턴
path =~ /(my-account|profile).*(%23|#).*(%2f%2e%2e%2f|\/\.\.\/)(resources|static)/   AND   x_cache = "hit"
```

---

## 5. 조치 — 취약한 설정 vs 안전한 설정

### 캐시·원본의 경로 해석을 일치시킨다 (근본 방어)

이 공격은 **캐시와 원본이 정규화·구분자를 다르게 처리**하기 때문에 생깁니다. 둘이 같은 규칙으로 디코딩·정규화·구분자 처리를 하면 성립하지 않습니다.

### 인코딩된 구분자·역참조를 거부한다

```java
// 안전: 인코딩된 슬래시·역참조·구분자를 서버 앞단에서 거부
StrictHttpFirewall firewall = new StrictHttpFirewall();
firewall.setAllowUrlEncodedSlash(false);       // %2f 거부
firewall.setAllowUrlEncodedPercent(false);     // 이중 인코딩 거부
firewall.setAllowUrlEncodedPeriod(false);      // %2e 거부
// # 같은 구분자를 경로에서 쓰지 않도록 라우팅 점검
```

### 개인 응답은 캐시 금지

```http
# 동적·개인화 응답에는 항상
Cache-Control: no-store, private
```

### CDN 쪽

- 정적 디렉터리 규칙을 **정규화 후** 적용하되, 그 정규화를 **원본과 동일하게** 맞춘다.
- 응답 `Content-Type`이 요청 확장자와 맞는지 검증한다 (예: Cloudflare **Cache Deception Armor**).

---

## 6. 배운 점

- 같은 "정규화 공격"도 **어느 쪽이 정규화하느냐**에 따라 payload가 뒤집힌다 (03 ↔ 04).
- 캐시가 정규화하면, **원본이 잘라낼 구분자**(`%23` 등)를 함께 끼워야 한다.
- 네 랩을 묶으면: **01 확장자, 02 구분자, 03 원본 정규화, 04 캐시 정규화** — 전부 "캐시와 원본이 URL을 다르게 읽는 차이"다.
- 방어의 핵심은 하나로 모인다. **둘의 URL 해석을 일치시키고, 개인 응답은 캐시하지 않는다.**
