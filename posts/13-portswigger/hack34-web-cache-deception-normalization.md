---
title: "PortSwigger 03. 웹 캐시 기만 — 원본 서버 정규화(..%2f)로 캐시 속이기"
date: 2026-12-09T23:45:00+09:00
weight: 3
tags: ["hacking", "ethical-hacking", "web-security", "web-cache-deception", "portswigger"]
summary: "[PortSwigger 공식 실습장 전용] 이번엔 구분자가 아니라 정규화 차이를 노린다. 원본 서버는 /resources/..%2fmy-account 를 디코딩·점세그먼트 해석해 /my-account 로 보고, 캐시는 글자 그대로 /resources 정적 파일로 보고 저장한다. 공개 디렉터리로 위장해 개인 페이지를 캐시에 심는 원리와 방어를 정리한다."
image: "./images/hack34-wcd-normalization.svg"
draft: false
---
> **PortSwigger 웹 보안 아카데미** | 난이도 ★★★★☆ | 예상 소요 1.5 ~ 2시간

> ⚠️ **실습 전 반드시 읽을 것**
> 이 글의 모든 테스트는 **PortSwigger Web Security Academy의 공식 실습장**에서만 진행했습니다. 이곳은 의도적으로 취약하게 만든 연습용 대상입니다. 허가 없이 타인의 사이트에 같은 기법을 시도하면 **정보통신망법 등으로 처벌**될 수 있습니다. 오늘의 목적은 **내 서비스에서 같은 캐시 설정 실수를 하지 않고, 일어나면 알아채는 것**입니다.
>
> 실습 랩: [Exploiting origin server normalization for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-origin-server-normalization)
> 개념 정리: [Web cache deception 주제](https://portswigger.net/web-security/web-cache-deception)

## 🎯 오늘의 목표

- **정규화(normalization)**가 무엇인지, 캐시와 원본 서버가 왜 다르게 하는지 설명할 수 있다
- **정적 디렉터리 캐시 규칙**(`/resources` 같은 접두사 저장)을 식별할 수 있다
- 인코딩된 점 세그먼트(`..%2f`)로 **원본 서버의 정규화를 악용**하는 원리를 안다
- 앞 편(구분자)과 이번 편(정규화)의 **차이**를 구분할 수 있다
- 캐시·원본의 경로 해석 일치와 경로 역참조 차단으로 **막는 법**을 안다

---

## 1. 이 랩의 위치 — 앞 편(구분자)과 뭐가 다른가

앞 편([PortSwigger 02, 구분자](../hack33-web-cache-deception-delimiters/))에서는 경로 **끝**에 `;wcd.js`를 붙여 캐시를 속였습니다. 서버가 `;` 뒤를 잘라내는 성질을 이용했죠.

이번엔 방향이 반대입니다. 경로 **앞**에 `..%2f`를 넣어, 공개 정적 디렉터리(`/resources`)로 시작하는 것처럼 위장합니다.

| | 02 (구분자) | 03 (정규화) |
|---|---|---|
| 붙이는 위치 | 경로 **끝** | 경로 **앞** |
| payload | `/my-account;wcd.js` | `/resources/..%2fmy-account` |
| 쓰는 트릭 | 구분자 `;` | 인코딩된 `../` (`..%2f`) |
| 노리는 캐시 규칙 | 정적 **확장자**(`.js`) | 정적 **디렉터리**(`/resources`) |

> 💡 공식 풀이대로 구분자 목록을 먼저 다 돌려봐도 이 랩에선 `?`만 반응합니다. `?`는 원래 쿼리 구분자라 공격에 쓸 수 없어, "구분자로는 안 되는구나" 확인하고 정규화 쪽으로 방향을 틉니다.

---

## 2. 원리 — 정규화 불일치

### 정규화가 뭔가

URL을 **표준 형태로 정리하는 것**입니다. 두 가지를 합니다.

1. **인코딩 풀기**: `%2f` → `/`
2. **점 세그먼트 해석**: `..` = "한 단계 위로". `/a/b/../c` → `/a/c`

### 핵심 — 요청은 두 군데를 거친다

![원본 서버 정규화 악용 개념도 — 캐시는 글자 그대로 /resources 로 보고 저장, 원본은 정규화해 /my-account 로 본다](./images/hack34-wcd-normalization.svg)

요청 `/resources/..%2fmy-account` 는 **캐시 → 원본 서버** 순서로 지나갑니다.

- **캐시(앞단)**: 주소를 글자 그대로만 봅니다. `%2f`도 `..`도 안 풉니다. "`/resources`로 시작하네? 공개 정적 파일, 저장!" 하고 규칙을 적용합니다.
- **원본 서버(뒷단)**: 정규화합니다. `%2f`를 `/`로 풀고 `../`를 해석해 `/my-account`로 봅니다. 그리고 개인 계정 페이지(API 키 포함)를 응답합니다.

돌아오는 길에 그 개인 페이지가 다시 캐시를 지나고, 캐시는 아까 "저장 대상"으로 찍었으니 **`/resources/..%2fmy-account` 키로 저장**합니다.

> 🧭 비유: 택배 상자에 "창고용"이라 써 붙였는데(캐시는 이 라벨만 봄), 안쪽 주소지는 "비밀 금고실"입니다(원본은 내용을 열어봄). 라벨만 보고 창고에 복사본을 둬버리니, 아무나 그 복사본을 집어갑니다.

### `/resources`는 원래 공개다

`/resources`는 CSS·JS·이미지 같은 **공개 정적 파일** 폴더입니다. 로그인 없이 누구나 받을 수 있고, 자주 안 바뀌어서 캐시가 통째로 저장합니다. 이 "공개라 캐시해도 된다"는 믿음을 역이용해, 개인 페이지를 그 폴더인 척 캐시에 심는 것입니다.

---

## 3. 재현 방법 (공식 풀이 흐름)

> 아래는 PortSwigger 공식 풀이의 흐름입니다. 실제 수행은 Burp Repeater/Intruder로 합니다.

**(1) 구분자 탐지 — 안 되는 것 확인**
`/my-account§§abc` 위치에 구분자 목록을 Intruder로 돌립니다. `?`만 200이 나오고, `?`는 쓸 수 없으니 정규화로 전환합니다.

**(2) 원본 서버 정규화 확인**
경로 앞에 임의 디렉터리 + 인코딩된 점세그먼트를 붙입니다.
```
/aaa/..%2fmy-account
```
200 + API 키가 오면, 원본 서버가 `..%2f`를 풀어 `/my-account`로 해석한다는 뜻입니다.

**(3) 정적 디렉터리 캐시 규칙 확인**
HTTP history에서 정적 리소스가 `/resources`로 시작하고 캐시된 흔적이 있는지 봅니다. `/resources/aaa` 를 두 번 보내 `X-Cache`가 `miss` → `hit`으로 바뀌면, `/resources` 접두사 기반 캐시 규칙이 있는 것입니다.

**(4) 익스플로잇 조립**
```
/resources/..%2fmy-account
```
200 + API 키 + `X-Cache: miss` → 다시 보내면 `hit`. 캐시에 개인 페이지가 저장됩니다.

**(5) 피해자 유인 (캐시 버스터 필수)**
피해자가 이전 캐시를 받지 않도록 임의 파라미터를 붙입니다.
```html
<script>document.location="https://LAB-ID.web-security-academy.net/resources/..%2fmy-account?wcd"</script>
```
Deliver exploit to victim → carlos가 열면 그의 페이지가 캐시에 저장됩니다.

**(6) 탈취 + 제출**
같은 URL(`/resources/..%2fmy-account?wcd`)을 열어 carlos의 API 키를 복사해 제출합니다.

---

## 4. 탐지 (개발·운영자 관점)

- 접근 로그에서 **경로에 인코딩된 역참조(`..%2f`, `%2e%2e%2f`)**가 섞인 요청을 찾습니다.
- 특히 **정적 디렉터리 접두사(`/resources`, `/static`, `/assets`)로 시작하는데 역참조가 들어간** 요청에 `X-Cache: hit`가 찍히면 위험 신호입니다.

```
# 예: 로그에서 의심 패턴
path =~ /^\/(resources|static|assets)\/.*(\.\.|%2e%2e|%2f)/   AND   x_cache = "hit"
```

---

## 5. 조치 — 취약한 설정 vs 안전한 설정

### 캐시·원본의 경로 해석을 일치시킨다

가장 근본적인 방어입니다. 캐시(CDN)도 원본 서버와 **같은 방식으로 정규화**하도록 맞춥니다. 둘이 똑같이 읽으면 이 공격은 성립하지 않습니다.

### 경로 역참조를 막는다

```java
// 안전: 인코딩된 슬래시·역참조를 거부
// Spring Security
StrictHttpFirewall firewall = new StrictHttpFirewall();
firewall.setAllowUrlEncodedSlash(false);        // %2f 거부
firewall.setAllowUrlEncodedPercent(false);      // 이중 인코딩 거부
// 기본값으로도 ..(path traversal)은 차단된다
```

### 개인 응답은 캐시 금지

```http
# 동적·개인화 응답에는 항상
Cache-Control: no-store, private
```

### CDN 쪽

- 정적 디렉터리 규칙을 **경로 정규화 후에** 적용하도록 설정한다.
- 응답 `Content-Type`이 요청 확장자와 맞는지 검증한다 (예: Cloudflare **Cache Deception Armor**).

---

## 6. 배운 점

- 정규화는 "URL을 정리하는 것"이다. `%2f` 디코딩 + `../` 해석.
- 공격의 핵심은 **캐시는 안 풀고, 원본은 푸는 해석 차이**다. 둘이 같으면 안 통한다.
- 정적 디렉터리 규칙(`/resources` 저장)은 편하지만, **경로를 글자로만 매칭하면** 위험하다.
- 앞 편과 묶으면: **02는 파일 확장자 속이기, 03은 폴더 경로 속이기**다.
