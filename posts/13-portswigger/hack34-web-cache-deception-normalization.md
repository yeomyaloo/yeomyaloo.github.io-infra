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

- **정규화**(normalization)가 무엇인지, 캐시와 원본 서버가 왜 다르게 하는지 설명할 수 있다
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

- 접근 로그에서 **경로에 인코딩된 역참조**(`..%2f`, `%2e%2e%2f`)가 섞인 요청을 찾습니다.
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

### nginx 쪽 (가장 흔한 리버스 프록시)

현실에서 캐시를 nginx(`proxy_cache`)로 두는 경우가 제일 많습니다. nginx에서 WCD를 부르는 **위험 패턴**과 **안전 설정**을 비교하면:

**① 확장자만 보고 캐시하는 패턴 — WCD의 표적**

```nginx
# ❌ 위험: URL이 .js/.css 로 끝나면 무조건 캐시
#    /my-account;wcd.js, /resources/..%2fmy-account 가 여기 걸림
location ~* \.(js|css|png|jpg|ico)$ {
    expires 1y;
    add_header Cache-Control "public";
}
```

```nginx
# ✅ 안전: 디스크에 실제 그 파일이 있을 때만 정적 처리, 없으면 앱으로
location /static/ {
    try_files $uri =404;        # 없는 파일이면 404 (가짜 .js 차단)
}
```

**② origin의 `no-store`를 존중하게 둔다 (이게 핵심)**

nginx의 `proxy_cache`는 **기본적으로 백엔드의 `Cache-Control: no-store/private`를 존중해서 캐시하지 않습니다.** 그러니 아래처럼 헤더를 무시하는 설정을 **쓰지 마세요.**

```nginx
# ❌ 절대 금지: origin 의 no-store 를 무력화함
# proxy_ignore_headers Cache-Control Set-Cookie;

# ✅ 개인 경로는 아예 캐시 제외로 못 박기
location /my-account {
    proxy_pass http://backend;
    proxy_no_cache 1;           # 응답 저장 안 함
    proxy_cache_bypass 1;       # 저장본 있어도 안 씀(항상 origin)
}
```

**③ 인코딩된 역참조·슬래시를 거부한다**

```nginx
# ✅ ..%2f, %2e%2e 같은 정규화 트릭 요청을 입구에서 차단
if ($request_uri ~* "(\.\.|%2e%2e|%2f)") {
    return 403;
}
```

> 💡 nginx는 `$uri` 기준 `location` 매칭 시 `../`를 **자체 정규화**합니다. 그래서 캐시 키와 백엔드 전달 경로가 어긋나지 않게 하려면, 위처럼 **의심 요청을 아예 막고** + **개인 경로는 캐시 제외**가 안전합니다.

**④ 한 번에 보는 안전 설정 (전체 예시)**

> ⚠️ 헷갈리기 쉬운 점: `proxy_cache`·`proxy_pass`는 **"막는 설정"이 아니라 캐시를 켜는(위험을 만드는) 설정**입니다. 실제로 막는 건 아래 주석 단 줄들(`proxy_no_cache`, `try_files =404`, `no-store` 존중, `return 403`)입니다.

```nginx
proxy_cache_path /var/cache/nginx keys_zone=zone:10m;

server {
    # (방어 1) 인코딩된 역참조/슬래시 요청은 입구에서 차단
    if ($request_uri ~* "(\.\.|%2e%2e|%2f)") { return 403; }

    # (방어 2) 정적은 "실제 파일이 있을 때만" — 가짜 .js 차단
    location /static/ {
        root /var/www;
        try_files $uri =404;        # 없는 파일이면 404
        expires 1y;
    }

    # (방어 3) 개인 경로는 아예 캐시에서 제외
    location /my-account {
        proxy_pass http://backend;
        proxy_no_cache 1;           # 응답 저장 안 함
        proxy_cache_bypass 1;       # 저장본 있어도 안 씀 → 항상 origin
    }

    # 나머지: 캐시를 쓰더라도 origin 의 Cache-Control 을 존중
    location / {
        proxy_pass http://backend;
        proxy_cache zone;
        # proxy_ignore_headers Cache-Control;   ← 절대 넣지 말 것(no-store 무력화)
    }
}
```

이 네 가지(`return 403` · `try_files =404` · `proxy_no_cache` · `no-store` 존중)가 nginx에서 WCD를 막는 실제 장치입니다.

### 로드밸런서 쪽

대부분의 L7 로드밸런서(**AWS ALB, HAProxy, Envoy**)는 **기본적으로 응답을 캐시하지 않습니다.** 그래서 "LB만 있고 캐시는 없다"면 WCD의 저장 대상이 없어 공격이 성립하지 않습니다. 다만 두 가지를 주의합니다.

**① 경로 접두사 라우팅 — 역참조로 엉뚱한 타깃에 갈 수 있다**

LB가 `/resources/* → 정적 서버`, `/* → 앱 서버` 식으로 **경로로 라우팅**하면, `..%2f`로 라우팅이 뒤틀릴 수 있습니다. 그래서 LB에서도 **역참조 요청을 거부**합니다.

```haproxy
# HAProxy — 디코딩 후 역참조/인코딩 슬래시 거부
http-request deny deny_status 403 if { path,url_dec -i -m reg (\.\.|%2f|%2e%2e) }

# 개인 경로는 캐시 기능이 있어도 끄고 앱 백엔드로만
acl is_private path_beg /my-account /account /profile
use_backend app_nocache if is_private
```

**② LB에 캐시 기능을 켠 경우 — nginx·CDN과 동일 원칙**

일부 Ingress 컨트롤러나 LB 앞단 캐시를 켰다면, 그건 공유 캐시이므로 **개인 응답 캐시 제외 + 경로 정규화 일치 + origin `no-store` 존중**을 그대로 적용합니다.

| LB | 기본 캐시 | WCD 관점 |
|---|---|---|
| **AWS ALB** | 캐시 안 함 | 저장 대상 아님. 단 path 기반 리스너 규칙은 정규화 주의 |
| **HAProxy** | 캐시 안 함(명시적 `cache` 섹션 써야 함) | 역참조 거부 룰 권장 |
| **Envoy / Ingress** | 보통 캐시 안 함 | 캐시 필터를 켰다면 개인 경로 제외 |

> 💡 정리하면, **캐시 안 하는 LB = WCD 무관**이지만, **경로로 라우팅**하는 이상 `..%2f` 같은 정규화 트릭은 **라우팅 오동작**을 부를 수 있으니 역참조 거부는 해두는 게 안전합니다.

---

## 6. 배운 점

- 정규화는 "URL을 정리하는 것"이다. `%2f` 디코딩 + `../` 해석.
- 공격의 핵심은 **캐시는 안 풀고, 원본은 푸는 해석 차이**다. 둘이 같으면 안 통한다.
- 정적 디렉터리 규칙(`/resources` 저장)은 편하지만, **경로를 글자로만 매칭하면** 위험하다.
- 앞 편과 묶으면: **02는 파일 확장자 속이기, 03은 폴더 경로 속이기**다.

---

## 7. 자주 묻는 것 — "캐시를 안 쓰면 안전한가?"

**Q. CDN을 안 쓰고 요청이 서버로 바로 가면 캐시 공격은 없는 건가요?**

맞습니다. 웹 캐시 기만·캐시 포이즈닝은 **중간에 응답을 저장해 공유하는 캐시가 있어야** 성립합니다. 저장돼 공유될 복사본이 없으면 꺼낼 것도 없습니다.

> ⚠️ 단, **CDN 안 씀 ≠ 캐시 없음**입니다. 아래가 하나라도 있으면 그것도 공유 캐시라 똑같이 노출됩니다.
>
> | 숨은 공유 캐시 | 예 |
> |---|---|
> | 리버스 프록시 캐시 | nginx `proxy_cache`, Apache `mod_cache` |
> | 캐시 전용 서버 | Varnish |
> | LB·게이트웨이 캐시 | 일부 로드밸런서, API Gateway |
>
> 기준은 "CDN을 쓰냐"가 아니라 **URL로 응답을 공유하는 캐시가 아예 없냐**입니다.

**두 가지 주의**

- **앱 자체 캐시**(Redis·Memcached)는 보통 DB 결과를 캐싱하는 것이라 이 공격 대상이 아닙니다. (단, HTTP 응답 전체를 URL 키로 캐싱하면서 쿠키를 안 가리면 위험해질 수 있습니다.)
- 캐시 공격이 없다고 **서버가 안전한 건 아닙니다.** SQLi·XSS·인증 우회·IDOR 같은 다른 공격은 별개로 남아 있습니다. 캐시로 인한 한 종류가 off 될 뿐입니다.

**Q. 개인 응답에 `no-store`를 붙이면 캐시 성능은 포기해야 하나요?**

아닙니다. `no-store`는 "아무도 캐시하지 마"라 성능을 다 버리는 거고, **캐시 이득을 보고 싶으면 값을 골라 쓰면** 됩니다. 핵심은 `Cache-Control`의 세 단계입니다.

| 값 | 누가 캐시하나 | WCD 위험 |
|---|---|---|
| `no-store` | 아무도 안 함(브라우저도) | 없음 (성능도 0) |
| `private, max-age=60` | **그 사용자 브라우저만** (공유 캐시 ❌) | **없음** ← 캐시 이득은 챙김 |
| `public, max-age=60` | 모두(CDN·프록시 포함) | 개인 응답이면 위험 ❌ |

상황별 선택:

- **그 사용자만 재사용** → `private, max-age` (대부분 여기. 브라우저 캐시 이득 + 공유 안 됨)
- **공유 캐시 성능이 꼭 필요** → 캐시 키에 사용자를 포함(`Vary: Authorization` 등)해 **사용자별로 따로 저장**. 단 적중률 낮고 실수하면 바로 유출이라 난이도 높음.
- **공용+개인이 한 페이지에 섞임** → **쪼개기.** 공용 뼈대는 `public`으로 공유 캐시에, 개인 조각은 `private`로 따로 로드(클라이언트 fetch·ESI).

> 💡 WCD 방어의 최소 조건은 사실 `no-store`가 아니라 **"공유 캐시에 안 들어가게"**(`private` 이상)입니다. 성능이 조금이라도 필요하면 `private`부터 생각하세요.

**Q. 그럼 '진짜 공용 데이터'는 뭔가요?**

로그인하든 안 하든 **누가 봐도 바이트가 똑같은 것**입니다.

| 종류 | 예시 |
|---|---|
| 정적 리소스 | JS·CSS·폰트·로고·favicon |
| 공개 페이지 | 랜딩·소개·요금제·약관·공지 |
| 문서·콘텐츠 | 블로그 글, 기술 문서, FAQ |
| 공개 API | 날씨·환율·국가/카테고리 목록 |
| 공개 카탈로그 | 상품 목록·상세(가격이 모두에게 동일할 때) |

> ⚠️ **공용처럼 보이는데 사실 개인화된 함정:** 상품 목록에 **내 등급 할인가**가 붙거나, 상세에 "**당신을 위한 추천**"·찜 여부가 뜨거나, 메인에 "**○○님 환영**"이 보이거나, **지역·계정별 재고**이거나, A/B·언어·통화로 화면이 갈리면 — 겉보기만 공용이고 **개인화**입니다. 기준은 똑같이 "**쿠키 빼고 요청해도 바이트가 완전히 같은가?**"입니다.
