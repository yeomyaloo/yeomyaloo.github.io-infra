---
title: "PortSwigger 01. 웹 캐시 기만 — 경로 매핑 불일치로 남의 세션 훔치기"
date: 2026-12-09T19:50:00+09:00
weight: 1
tags: ["hacking", "ethical-hacking", "web-security", "web-cache-deception", "portswigger"]
summary: "[PortSwigger 공식 실습장 전용] 웹 캐시 기만이 캐시와 원본 서버가 같은 URL을 다르게 해석하는 데서 생긴다는 것을 이해하고, 경로 매핑 불일치를 이용해 피해자의 API 키가 담긴 응답을 캐시에 저장시킨 뒤 쿠키 없이 꺼내 보는 과정을 재현한다. 방어는 동적 응답의 Cache-Control no-store와 CDN 설정 점검으로 한다."
image: "./images/hack32-wcd-evidence1.jpg"
draft: false
---
> **PortSwigger 웹 보안 아카데미** | 난이도 ★★★☆☆ | 예상 소요 1 ~ 1.5시간

> ⚠️ **실습 전 반드시 읽을 것**
> 이 글의 모든 테스트는 **PortSwigger Web Security Academy의 공식 실습장**에서만 진행했습니다. 이곳은 의도적으로 취약하게 만든 연습용 대상입니다. 허가 없이 타인의 사이트에 같은 기법을 시도하면 **정보통신망법 등으로 처벌**될 수 있습니다. 이 글의 목적은 **내 서비스에서 같은 캐시 설정 실수를 하지 않고, 일어나면 알아채는 것**입니다.
>
> 실습 랩: [Exploiting path mapping for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-mapping)
> 개념 정리: [Web cache deception 주제](https://portswigger.net/web-security/web-cache-deception)

## 🎯 오늘의 목표

- 웹 캐시 기만이 **캐시와 원본 서버가 같은 URL을 다르게 해석**하는 문제라는 것을 설명할 수 있다
- 경로 매핑 불일치를 **직접 찾아내고**, `.js` 확장자 캐시 규칙에 걸리는 요청을 만들 수 있다
- 피해자 응답을 캐시에 심은 뒤 **쿠키 없이** 꺼내는 공격을 재현할 수 있다
- 응답의 `Content-Type` · `Cache-Control` · `X-Cache` 헤더로 **취약 여부를 판단**할 수 있다
- 동적 응답 캐시 금지와 CDN 설정으로 **막는 법**을 안다

---

## 1. 웹 캐시 기만이란

웹 캐시 기만(Web Cache Deception)은 **캐시를 속여, 개인정보가 담긴 동적 응답을 저장하게 만드는** 취약점입니다.

원인은 하나입니다. **캐시 서버와 원본 서버가 같은 URL을 다르게 해석**한다는 것.

흐름은 이렇습니다.

1. 공격자가 피해자에게 악성 URL을 열게 한다.
2. 캐시는 그 요청을 정적 파일 요청으로 착각하고 응답을 저장한다.
3. 공격자가 같은 URL로 접속해 캐시된 피해자 정보를 꺼낸다.

![웹 캐시 기만 전체 흐름 — 저장 단계에서 로그인한 피해자 응답이 공유 캐시에 저장되고, 탈취 단계에서 공격자가 쿠키 없이 같은 URL로 꺼낸다](./images/hack32-wcd-flow.svg)

> 핵심은 **세 역할의 분리**입니다. 로그인하는 건 **피해자**, 데이터가 고이는 곳은 **공유 캐시(CDN·프록시)**, 꺼내 가는 건 **비회원 공격자**. 공격자는 피해자에게서 직접 데이터를 받는 게 아니라, 공유 캐시에 남은 피해자 응답을 같은 URL로 꺼냅니다.

### 캐시 기만 vs 캐시 포이즈닝

둘 다 캐시를 악용하지만 방향이 반대입니다.

| 구분 | 무엇을 하나 |
|---|---|
| 캐시 포이즈닝 | 악성 콘텐츠를 캐시에 **넣어** 다른 사용자에게 뿌린다 |
| 캐시 기만 | 피해자의 민감한 콘텐츠를 캐시에 **남게** 해서 공격자가 꺼내 본다 |

### 먼저 짚고 가기 — '개인 응답'이란?

이 글에서 계속 나오는 **개인 응답(개인화 응답)**은, **로그인한 사용자가 누구냐에 따라 내용이 달라지는 응답**을 말합니다. 법적 "개인정보(이름·주민번호)"보다 넓은 개념입니다.

| | 개인 응답 (캐시 금지 대상) | 공용 응답 (캐시해도 됨) |
|---|---|---|
| 뜻 | 로그인한 사람마다 내용이 **다름** | 누가 요청하든 **똑같음** |
| 예 | `/my-account`(내 API 키), 장바구니, 설정값, **권한별로 다른 목록 조회** | `/app.js`, `/logo.png`, 공개 상품목록 |

> 💡 **리트머스 시험: "쿠키(로그인)를 빼고 요청하면 내용이 달라지나?"**
> - 달라진다 → **개인 응답** → 공유 캐시에 저장 금지(`Cache-Control: no-store, private`)
> - 똑같다 → 공용 응답 → 캐시해도 안전
>
> 주의할 함정: **목록 조회(`/orders`, `/documents`)도 로그인 권한에 따라 결과가 달라지면 개인 응답**입니다. "리스트니까 공개겠지" 하고 캐시하면, 관리자가 받은 전체 목록이 일반 사용자에게 그대로 나가는 사고가 납니다. PII가 아니어도, **로그인·권한에 따라 한 글자라도 달라지면** 개인 응답으로 취급하세요.

---

## 2. 실습 환경

- 내 계정: `wiener : peter`
- 목표: 피해자 **carlos의 API 키** 탈취
- `/my-account` 엔드포인트가 로그인한 사용자의 API 키를 보여준다

---

## 3. 공격 원리 — 경로 매핑 불일치

원본 서버와 캐시가 URL을 리소스에 매핑하는 방식이 다릅니다.

| 주체 | `/my-account/wcd.js` 를 어떻게 보나 |
|---|---|
| 원본 서버 (REST 방식) | `/my-account` 엔드포인트로 보고 뒤의 `wcd.js`는 무시 → **계정 정보 반환** |
| 캐시 (파일 방식) | `/my-account` 디렉터리 안의 `wcd.js` 파일로 봄 → `.js` 캐시 규칙에 걸려 **저장** |

이 틈을 이용하면, 캐시에는 정적 파일처럼 보이지만 실제로는 개인 계정 페이지인 응답을 저장시킬 수 있습니다.

### 왜 하필 `.js`인가 — 캐시는 "내용"이 아니라 "URL 꼬리표"를 본다

꼭 `.js`일 필요는 없습니다. **캐시가 자동으로 저장하는 정적 파일 확장자**면 무엇이든 됩니다. CDN·프록시는 성능을 위해 정적 리소스를 기본으로 캐싱하도록 설정돼 있습니다.

```
.js  .css  .png  .jpg  .ico  .woff  .svg ...  →  "정적 파일이네, 캐시하자"
```

JS·CSS·이미지는 모든 사용자에게 똑같고 자주 바뀌지 않으니 캐싱하는 게 **정상**입니다. 문제는 캐시가 **응답의 실제 내용을 확인하지 않고, URL 끝의 확장자만 보고** 저장을 결정한다는 점입니다.

```
/my-account/wcd.js
   ├ 캐시: "끝이 .js → 정적 파일. 저장!"   (내용은 안 봄)
   └ 서버: ".js 무시 → /my-account 처리"   (개인 계정 HTML 반환)
```

캐시가 저장한 건 실제로는 자바스크립트가 아니라 **개인정보가 담긴 HTML**입니다. 이 **"URL 꼬리표 ≠ 실제 내용"** 불일치가 취약점의 핵심입니다.

| 꼬리표 | 되나 | 이유 |
|---|---|---|
| `/my-account/x.css` | ✅ | 캐시가 `.css`를 캐싱하면 걸림 |
| `/my-account/x.png` | ✅ | 이미지 캐시 규칙에 걸림 |
| `/my-account?x=1.js` | ❌ | 쿼리스트링 속 `.js`는 경로가 아님 — **경로가 `.js`로 끝나야** 함 |

즉 공격자는 그 사이트 캐시가 캐싱하는 확장자를 하나 골라, 개인정보 엔드포인트 **경로 끝**에 붙이기만 하면 됩니다.

---

## 4. 재현 단계

### (1) 원본 서버가 경로 뒷부분을 무시하는지 확인

`/my-account` 뒤에 `/wcd.js`를 붙여 요청했습니다. 그런데도 응답은 `Content-Type: text/html`로 **계정 페이지**가 왔습니다.

→ 서버가 `.js`를 무시하고 `/my-account`로 처리한다는 뜻. 경로 매핑 불일치 확정입니다.

### (2) 그 응답이 캐시 가능한지 확인

같은 응답 헤더에서 두 가지를 봤습니다.

```http
Content-Type: text/html; charset=utf-8    # .js 요청인데 HTML(계정 페이지) 반환
Cache-Control: max-age=30                 # 개인정보인데 30초 캐시 허용 (취약점)
```

개인 계정 페이지라면 `Cache-Control: no-store`여야 정상입니다. `max-age=30`이 붙어 있는 것 자체가 설정 실수입니다.

![증거 1 .js 요청인데 HTML 계정 페이지가 오고 Cache-Control max-age=30 이 붙음](./images/hack32-wcd-evidence1.jpg)

### (3) exploit server로 피해자 유인

> **exploit server란?** PortSwigger 랩이 주는 **공격자 역할의 가짜 사이트**입니다. 내가 HTML 페이지 하나를 올려두고, 랩의 피해자 봇(carlos)이 그 페이지를 열게 만들 수 있습니다. 현실의 "피싱 링크를 보내는 것"을 랩 안에서 안전하게 흉내 낸 것입니다.

exploit server의 Body에 아래 리다이렉트 스크립트를 저장했습니다.

```html
<script>document.location="https://LAB-ID.web-security-academy.net/my-account/wcd.js"</script>
```

버튼 역할은 이렇습니다.

| 버튼 | 하는 일 |
|---|---|
| **Store** | 위 내용을 exploit 서버에 저장 |
| **View exploit** | 내가 직접 열어서 확인 (동작 테스트) |
| **Deliver exploit to victim** | carlos가 이 URL을 열게 만듦 (= "보내기") |
| **Access log** | 누가 언제 접근했는지 로그 확인 |

`Deliver exploit to victim`을 누르면, carlos 브라우저가 내 exploit 페이지를 엽니다. 그 안의 `document.location` 스크립트가 carlos를 **자동으로** `/my-account/wcd.js`로 이동시킵니다. carlos는 로그인 상태라 **로그인 쿠키가 실린 채** 요청이 나가고, 캐시는 이걸 `.js` 정적 파일로 착각해 **carlos의 계정 페이지를 저장**합니다.

> 즉 "메일을 보낸다"기보다, **exploit URL 하나를 carlos가 열게 하고, 그 페이지가 carlos를 목표 URL로 리다이렉트**시키는 방식입니다. CSRF·XSS 쪽 랩 중에는 진짜 "Email client"로 링크를 보내는 유형도 있지만, 이 웹 캐시 기만 랩은 **리다이렉트 방식**입니다.

### (4) 캐시에 저장된 carlos 응답 꺼내기

**쿠키 없이** 똑같은 URL을 요청했습니다.

```js
const r = await fetch('/my-account/wcd.js', { credentials: 'omit' });
```

캐시 키는 **URL만** 보고 쿠키는 보지 않습니다. 그래서 방금 carlos가 저장해 둔 응답이 그대로 돌아왔습니다.

```http
X-Cache: hit        # 캐시에서 제공됨
username: carlos    # 피해자 응답
```

응답 본문에 carlos의 API 키가 그대로 들어 있었습니다.

![증거 2 쿠키 없이 요청했는데 X-Cache hit, carlos 계정 응답이 그대로 옴](./images/hack32-wcd-evidence2.jpg)

### (5) 제출

꺼낸 carlos의 API 키를 Submit solution에 제출 → 랩 해결.

> 참고: 이 랩의 제출 버튼은 브라우저 기본 `prompt()` 창을 띄우는데, 내부적으로는 `/submitSolution` 으로 `answer` 파라미터를 POST합니다. 서버가 `{"correct":true}`로 응답하면 해결입니다.

---

## 5. 핵심 한 줄

로그인하지 않은 공격자가, carlos의 쿠키 없이도, **캐시에 남은 carlos의 개인 페이지를 그대로 받아봤다.** 이것이 웹 캐시 기만입니다.

---

## 6. 탐지와 방어 (개발·운영자 관점)

### "`.js`를 통째로 차단하면 되지 않나?" → 안 된다

사이트에는 **진짜 `.js`·`.css`·이미지 파일이 수두룩**합니다(화면을 그리는 스크립트·스타일·이미지). 정적 확장자 요청을 통째로 막으면 **사이트 자체가 안 돌아갑니다.** 막아야 할 것은 "진짜 정적 파일"이 아니라 **"정적인 척하는 가짜"**입니다. 그래서 방어는 "차단"이 아니라 **"구분"** 으로, 아래 3겹으로 합니다.

| 층 | 방어 | 무엇을 하나 |
|---|---|---|
| **① 원본 서버** (뿌리) | 경로 꼬리표 무시 금지 | `/my-account/wcd.js` 같은 가짜 경로는 **404**로 돌려준다. 그러면 캐시에 저장될 개인정보 응답 자체가 안 생긴다 |
| **② 원본 서버** | 개인 응답 캐시 금지 | 동적·개인화 응답에 `Cache-Control: no-store, private`을 붙여, 확장자가 뭐든 **애초에 저장 불가**로 만든다 |
| **③ 캐시(CDN)** | 확장자 ↔ 내용 일치 검증 | URL은 `.js`인데 응답이 `text/html`이면 **캐시 거부**. Cloudflare **Cache Deception Armor**가 이 역할. "가짜 정적"만 골라 걸러낸다 |

> 💡 ③이 바로 "정적 확장자를 통째로 막자"는 직관의 **정답 버전**입니다. 확장자로 차단하는 게 아니라, **확장자와 실제 Content-Type이 맞는지**를 봐서 "정적인 척하는 HTML"만 캐시에서 거릅니다.

세부 체크리스트:

- 동적·개인화 응답에는 항상 `Cache-Control: no-store, private`을 설정한다.
- CDN 규칙이 원본의 `Cache-Control` 헤더를 **덮어쓰지 않게** 한다.
- CDN의 캐시 기만 방어 기능을 켠다. 예: Cloudflare **Cache Deception Armor**는 응답의 `Content-Type`이 URL 확장자와 맞는지 검증한다.
- 캐시와 원본 서버가 **URL 경로를 해석하는 방식을 일치**시킨다 (REST 라우팅 vs 파일 경로).
- 로그에서 개인정보 엔드포인트가 `.js`·`.css` 같은 정적 확장자로 요청되며 `X-Cache: hit`가 찍히는 패턴을 알림으로 건다.

### 프레임워크별 방어 코드 — SQL 인젝션의 `PreparedStatement`처럼

SQL 인젝션에 PreparedStatement가 "이것만 쓰면 거의 끝"인 것처럼, WCD의 1순위 정답은 **개인 응답에 `Cache-Control: no-store`** 입니다. 캐시가 애초에 저장을 못 하게 만들면 공격이 성립하지 않습니다.

#### 1순위 — 개인 응답에 `no-store` (가장 확실)

| 프레임워크 | 코드 |
|---|---|
| **Spring (Java)** | Spring Security가 인증 응답에 **자동으로** `no-cache, no-store, ...` 부착. 수동: `ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(x)` |
| **Express (Node)** | `app.use('/my-account', require('nocache')())` 또는 `res.set('Cache-Control','no-store, private')` |
| **Django** | 뷰에 `@never_cache` 데코레이터 |
| **Flask** | `@app.after_request`에서 개인 경로에 `Cache-Control: no-store, private` |
| **ASP.NET Core** | `[ResponseCache(NoStore = true, Location = ResponseCacheLocation.None)]` |
| **Laravel (PHP)** | 미들웨어에서 `response()->header('Cache-Control','no-store, private')` |

```java
// Spring 예시 — Spring Security를 켜두면 기본으로 막히고, 명시하려면:
return ResponseEntity.ok()
        .cacheControl(CacheControl.noStore())
        .body(account);
```

#### 2순위 — 라우팅 엄격화 (없는 경로는 404)

| 플랫폼 | 설정 |
|---|---|
| **Spring** | `spring.mvc.pathmatch.matching-strategy=path_pattern_parser` (접미사 패턴 매칭 차단, Spring 6 기본) |
| **PHP** | `cgi.fix_pathinfo=0` (php.ini) · `AcceptPathInfo Off` (Apache) |
| **nginx** | `location /my-account { try_files $uri =404; }` |

#### 3순위 — CDN 레벨 (보조 방어막)

- **Cloudflare**: `Cache Deception Armor` 켜기 — URL 확장자와 응답 `Content-Type`이 다르면 캐시 거부.
- 공통: 캐시 규칙이 **origin의 `Cache-Control`을 존중**하게, 개인 응답은 **`Vary`로 캐시 키에 인증 반영**.

> **우선순위 비유:** 1순위 `no-store` = **PreparedStatement**(이것만 해도 거의 끝) · 2순위 라우팅 엄격화 = 입력 화이트리스트 · 3순위 CDN Armor = WAF. 겹겹이(defense in depth) 쌓는 게 정석입니다.

---

## 7. 배운 점

- 상태코드 `200`은 아무것도 증명하지 않는다. 판단은 `Content-Type` · `Cache-Control` · `X-Cache` 헤더로 한다.
- 확장자 기반 캐시 규칙은 **경로**가 `.js`로 끝날 때 걸린다. 쿼리스트링(`?x=...js`) 안의 `.js`로는 안 걸린다.
- 캐시 키가 쿠키를 포함하지 않으면, 로그인 사용자의 응답이 그대로 공유될 수 있다.
