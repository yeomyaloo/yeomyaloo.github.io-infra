---
title: "PortSwigger 02. 웹 캐시 기만 — 경로 구분자(;)로 캐시 속이기"
date: 2026-12-09T23:00:00+09:00
weight: 2
tags: ["hacking", "ethical-hacking", "web-security", "web-cache-deception", "portswigger"]
summary: "[PortSwigger 공식 실습장 전용] 원본 서버와 캐시가 구분자 문자를 다르게 해석하는 틈을 찾는다. /my-account 뒤에 문자 하나씩 붙여 원본 서버가 세미콜론(;)을 구분자로 쓴다는 것을 알아내고, /my-account;wcd.js 로 개인 페이지를 캐시에 심어 쿠키 없이 꺼낸다. 방어는 Spring 매트릭스 변수 비활성화와 Cache-Control no-store 로 한다."
image: "./images/hack33-wcd-delimiter.svg"
draft: false
---
> **PortSwigger 웹 보안 아카데미** | 난이도 ★★★☆☆ | 예상 소요 1 ~ 1.5시간

> ⚠️ **실습 전 반드시 읽을 것**
> 이 글의 모든 테스트는 **PortSwigger Web Security Academy의 공식 실습장**에서만 진행했습니다. 이곳은 의도적으로 취약하게 만든 연습용 대상입니다. 허가 없이 타인의 사이트에 같은 기법을 시도하면 **정보통신망법 등으로 처벌**될 수 있습니다. 오늘의 목적은 **내 서비스에서 같은 캐시 설정 실수를 하지 않고, 일어나면 알아채는 것**입니다.
>
> 실습 랩: [Exploiting path delimiters for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters)
> 개념 정리: [Web cache deception 주제](https://portswigger.net/web-security/web-cache-deception)

## 🎯 오늘의 목표

- 원본 서버와 캐시가 **구분자 문자를 다르게 해석**하는 틈을 설명할 수 있다
- 엔드포인트 뒤에 문자를 하나씩 붙여 **원본 서버가 쓰는 구분자**를 직접 찾아낼 수 있다
- 찾은 구분자 + 정적 확장자로 **개인 페이지를 캐시에 저장**시키고, 쿠키 없이 꺼낼 수 있다
- 응답의 `X-Cache` 헤더로 **캐시 적중을 눈으로 확인**할 수 있다
- Spring 매트릭스 변수 비활성화와 `Cache-Control`로 **막는 법**을 안다

---

## 1. 이 랩의 위치 — 앞 편(경로 매핑)과 뭐가 다른가

앞 편([PortSwigger 01, 경로 매핑](../hack32-web-cache-deception/))에서는 `/my-account/wcd.js`처럼 **경로 세그먼트**를 하나 더 붙였습니다. 서버가 REST 방식으로 뒤를 무시하는 걸 이용했죠.

이번에는 세그먼트가 아니라 **구분자 문자 하나**를 씁니다. 원본 서버만 그 문자를 "여기서부터 잘라라"로 보고, 캐시는 그냥 경로의 일부로 봅니다.

| 구분 | 01 (경로 매핑) | 02 (구분자) |
|---|---|---|
| 붙이는 것 | 경로 세그먼트 `/wcd.js` | 구분자 문자 `;wcd.js` |
| 원본 서버 | 뒤 세그먼트 무시 (REST) | `;` 뒤를 잘라냄 (Spring) |
| 캐시 | 전체를 `.js` 파일로 봄 | 전체를 `.js` 파일로 봄 |

---

## 2. 원리 — 구분자 불일치

구분자는 URL에서 요소의 경계를 나누는 문자입니다. 표준이 느슨해서 **프레임워크마다 다르게** 씁니다.

![구분자 불일치 개념도 — 서버는 세미콜론에서 자르고 캐시는 안 잘라 .js 정적 파일로 보고 저장한다](./images/hack33-wcd-delimiter.svg)

| 서버/기술 | 구분자 | 동작 예: `/profile;foo.css` |
|---|---|---|
| **Java Spring** | `;` | matrix variable 구분자 → `;` 뒤를 잘라 `/profile` 반환 |
| **Ruby on Rails** | `.` | 응답 포맷 구분자. `.ico`는 모르는 포맷이라 HTML 반환 |
| **OpenLiteSpeed** | `%00` | 인코딩된 널 문자를 구분자로 → `/profile`로 해석 |

핵심은 이겁니다. **원본 서버는 구분자로 보고 뒤를 자르는데, 캐시는 안 자른다.** 그래서 캐시는 `.js`로 끝나는 전체 경로를 보고 "정적 파일"이라며 저장합니다.

> 💡 브라우저가 먼저 인코딩하는 문자(`{`, `}`, `<`, `>`)나 경로를 자르는 `#`은 공격에 못 씁니다. 그럴 땐 인코딩된 버전(`%00`, `%09` 등)을 시도합니다.

---

## 3. 재현 단계

### (1) 원본 서버가 쓰는 구분자 찾기

방법은 단순합니다. `/my-account` 뒤에 **문자 하나 + 임의 문자열**을 붙여서 응답을 봅니다.

- 응답이 **계정 페이지와 같으면** → 그 문자가 구분자 (서버가 뒤를 자름)
- 응답이 **404면** → 구분자 아님

쿠키 없이 상태코드만 비교했습니다. `;`만 리다이렉트(=`/my-account`로 처리)되고 나머지는 404였습니다.

![증거 1 세미콜론만 /my-account 로 처리되고 나머지 문자는 404](./images/hack33-wcd-evidence1.svg)

→ **원본 서버는 `;`(세미콜론)을 구분자로 사용** (Java Spring의 matrix variable 방식).

#### 세미콜론이 왜 구분자일까 — Spring matrix variable

Spring은 URL 경로 세그먼트 안에 `;key=value` 형태로 값을 넣는 **matrix variable** 문법을 지원합니다.

```
/cars;color=red;year=2012   →  경로는 /cars, 변수 color=red, year=2012
```

Spring은 `;` 이후를 **경로가 아니라 변수로** 보고 라우팅 경로에서 떼어냅니다. 그래서 `/my-account;wcd.js`도 `;wcd.js`를 "변수"로 취급해 **경로**(`/my-account`)로 처리하죠. 반면 캐시는 이 문법을 모르니 `;wcd.js`를 **경로의 일부**로 보고 전체를 `.js` 파일로 취급합니다. 이 차이가 틈입니다.

#### 서버마다 다른 구분자들 — 후보를 넓혀서 시도

`;` 하나만 있는 게 아닙니다. 서버·프레임워크마다 "여기서부터 자르기"로 쓰는 문자가 달라서, 막히면 아래 후보를 **하나씩** 시도합니다.

| 구분자 | 쓰는 곳 / 의미 | 예 |
|---|---|---|
| `;` | Java Spring — matrix variable | `/my-account;x.js` |
| `.` | Ruby on Rails — 응답 포맷 지정 | `/my-account.css` |
| `%00` | OpenLiteSpeed 등 — 인코딩된 널 바이트 | `/my-account%00x.js` |
| `%09` / `%0a` / `%0d` | 탭 / 개행(LF) / 캐리지리턴 — 일부 서버가 경계로 인식 | `/my-account%09x.js` |
| `%23` | `#`의 인코딩 — 원본만 조각(fragment) 시작으로 보는 경우 | `/my-account%23x.js` |
| `,` | 일부 서버·프록시 | `/my-account,x.js` |

> 💡 **왜 이렇게 제각각일까?** URL 표준(RFC 3986)이 경로 내부의 이런 문자 처리를 세세히 규정하지 않아, 각 프레임워크·서버가 **자기 관례로** 특정 문자를 재사용합니다. 캐시(CDN)는 또 별개 제품이라 해석이 안 맞고, 그 **불일치**가 바로 공격 지점이 됩니다. 그래서 `{`, `}`, `#`처럼 브라우저가 먼저 처리해버리는 문자는 **인코딩된 형태**(`%00`, `%09`, `%23`…)로 넣어 서버까지 원문이 도달하게 합니다.

### (2) 캐시가 저장하는지 확인

로그인한 상태로 `/my-account;wcd.js`에 접속하면 **내 계정 페이지가 캐시에 저장**됩니다. 그 뒤 **쿠키 없이** 같은 URL을 요청했습니다.

```js
const r = await fetch('/my-account;wcd.js', { credentials: 'omit' });
```

결과: `X-Cache: hit`. 쿠키가 없는데도 **로그인 계정 페이지**(API 키 포함)가 그대로 왔습니다.

![증거 2 쿠키 없이 요청했는데 X-Cache hit, 계정 페이지가 그대로 옴](./images/hack33-wcd-evidence2.svg)

> 💡 위 증거는 내 계정(wiener)으로 "개인 페이지가 캐시돼 비로그인 요청에 제공된다"는 취약점 자체를 보인 것입니다. 실제 공격에서는 피해자에게 이 URL을 열게 해 **피해자의 페이지**를 캐시에 심습니다.

### (3) 피해자 유인

exploit server의 Body에 리다이렉트를 넣고 Deliver exploit to victim으로 carlos에게 보냅니다.

```html
<script>document.location="https://LAB-ID.web-security-academy.net/my-account;wcd.js"</script>
```

carlos가 열면 그의 쿠키가 실린 채 `/my-account;wcd.js`를 요청 → **carlos 계정 페이지가 캐시에 저장**됩니다.

### (4) 탈취 + 제출

`max-age=30` 이라 캐시는 30초만 삽니다. **꺼내기와 제출을 한 번에** 처리해 시간 안에 넣습니다.

```js
const r = await fetch('/my-account;wcd.js', { credentials: 'omit' });
const key = (await r.text()).match(/Your API Key is: ([A-Za-z0-9]+)/)[1];
await fetch('/submitSolution', {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  credentials: 'include',
  body: 'answer=' + encodeURIComponent(key)
});
```

서버가 `{"correct":true}`로 응답하면 해결입니다.

---

## 4. 탐지 (개발·운영자 관점)

구분자 공격은 로그에서 이렇게 보입니다.

- 개인정보 엔드포인트(`/my-account` 등)가 **구분자 + 정적 확장자**로 요청됨: `/my-account;x.js`, `/profile;a.css`
- 같은 요청에 `X-Cache: hit`가 찍힘 (비로그인 요청에 개인 응답이 제공됨)

접근 로그에서 "동적 엔드포인트인데 `.js`·`.css`·`.ico`로 끝나고, 경로 안에 `;`·`%00`·`%3b` 같은 구분자가 섞인 요청"을 알림으로 겁니다.

```
# 예: 로그에서 의심 패턴
path =~ /\/(my-account|profile|settings)[;.%].*\.(js|css|ico)$/  AND  x_cache = "hit"
```

---

## 5. 조치 — 취약한 설정 vs 안전한 설정

### Spring 쪽 — 매트릭스 변수 비활성화

```java
// 취약: 기본값. /my-account;wcd.js 가 /my-account 로 처리됨
// (세미콜론 뒤를 matrix variable 로 잘라냄)

// 안전: 세미콜론 내용 제거 + 매트릭스 변수 끄기
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void configurePathMatch(PathMatchConfigurer configurer) {
        UrlPathHelper helper = new UrlPathHelper();
        helper.setRemoveSemicolonContent(true); // ; 뒤를 경로에서 제거
        configurer.setUrlPathHelper(helper);
    }
}
```

### 공통 — 개인 응답은 캐시 금지

```http
# 동적·개인화 응답에는 항상
Cache-Control: no-store, private
```

### CDN 쪽

- 캐시 규칙이 원본의 `Cache-Control`을 **덮어쓰지 않게** 설정한다.
- 응답 `Content-Type`이 URL 확장자와 맞는지 검증하는 기능을 켠다 (예: Cloudflare **Cache Deception Armor**).
- 캐시와 원본 서버가 **구분자를 같은 방식으로** 해석하도록 맞춘다.

---

## 6. 배운 점

- 구분자는 프레임워크마다 다르다. `;`(Spring), `.`(Rails), `%00`(OpenLiteSpeed)이 대표적이다.
- 찾는 법은 단순하다. **문자 하나씩 붙여 계정 페이지가 나오는지** 보면 된다.
- 한 번 찾은 구분자는 **여러 엔드포인트에 재사용**되는 경우가 많다 (서버 전체가 같은 규칙).
- 방어의 핵심은 두 가지. **개인 응답 캐시 금지** + **캐시·원본의 URL 해석 일치**.
