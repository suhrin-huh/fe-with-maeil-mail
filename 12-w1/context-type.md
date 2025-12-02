# `Context-Type` 헤더에 대해 설명해주세요.

## `Context-Type`

HTTP 헤더는 데이터를 단순히 보내는 것이 아니라 어떻게 해석해야 하는지까지 명확히 규정해주는 메타 정보다. 그중에서도 `Context-Type` 헤더는 클라이언트와 서버가 서로 다른 환경, 언어, 프레임워크를 사용하고 있어도 데이터를 읽지 않도록 도와주는 핵심 장치다. 만약 `Context-Type` 규약이 없다면 브라우저는 JSON을 텍스트로 렌더링할 수도 있고, 서버는 파일을 이미지인지 아닌지조차 구분하지 못한다. 즉, `Context-Type`은 웹 통신의 공용 언어라고 할 수 있다.

## `Context-Type`의 역할

HTTP에서 실제 전송되는 데이터는 그저 바이트 스트림일 뿐이다. 콘텐츠가 HTML인지, JSON인지, 이미지인지, 아니면 바이너리 파일인지 서버나 클라이언트가 스스로 추측해야 하는 상황을 생각해보자.

- HTML을 JSON처럼 파싱 => 브라우저 에러 발생
- JSON을 form-urlencoded로 잘못 처리 -> 서버에서 body 파싱 실패
- 파일 업로드인데 일반 텍스트로 인식됨 -> 파일 손상 발생

이러한 문제를 해결하기 위하여 `Context-Type`은 데이터의 형식(MIME Type)을 선언해 해석 방식을 확정한다.

## MIME 타입 구조와 예시

`Context-Type`은 MIME 타입 규칙을 따른다.'

일반적으로 프론트엔드 환경에서 자주 쓰는 것은 다음과 같다.

| 데이터 종류           | Content-Type                                    |
| --------------------- | ----------------------------------------------- |
| JSON                  | `application/json`                              |
| HTML                  | `text/html`                                     |
| 일반 텍스트           | `text/plain`                                    |
| 폼 전송               | `application/x-www-form-urlencoded`             |
| 파일 업로드(멀티파트) | `multipart/form-data`                           |
| CSS                   | `text/css`                                      |
| JavaScript            | `text/javascript` 또는 `application/javascript` |

`charset=utf-8`처럼 추가 파라미터가 따라오는 경우도 있으며, 특히 HTML 문서나 JSON 응답에서 인코딩 문제를 방지할 때 중요하다.

## 실무에서 `Context-Type`이 중요한 이유

### 올바른 파싱 보장

예를 들어 Express 서버는 application/json이 아니면 기본적으로 JSON 파싱을 시도하지 않는다.

```js
// 잘못된 예시 - 클라이언트
fetch("/api/user", {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded",
  },
  body: JSON.stringify({ name: "Alice" }),
});
```

서버는 JSON을 받을 준비가 되어 있지 않으므로 body를 제대로 읽지 못한다.

### 브라우저가 콘텐츠 렌더링 방식을 결정

HTML을 `text/plain`으로 응답하면 브라우저는 화면에 그대로 문자열을 출력한다.

```html
<!-- Content-Type: text/plain -->

<html>
  <body>
    안녕하세요
  </body>
</html>
```

위의 경우 브라우저는 태그를 텍스트로 인식하고 문자 그대로를 보여준다.

### 보안 문제

또한 보안(CORS / XSS)에도 영향을 줄 수 있다. 예를 들어 `text/html`로 전송되는 응답은 DOM으로 렌더링되어 스크립트 실행 위험(XSS)이 생긴다. 반면 JSON 응답인 `application/json`은 기본적으로 DOM으로 렌더링되지 않아 렌더링 기반 공격을 예방하는 데 도움된다.

## 파일 업로드에서의 `Context-Type`: `multipart/form-data`

일반적인 폼 전송(`application/x-www-form-urlencoded`)은 파일 바이너리 데이터를 포함할 수 없다. 그래서 파일 업로드는 반드시 multipart/form-data를 사용한다.

```html
<form enctype="multipart/form-data" method="POST">
  <input type="file" name="name" />
  <button>Upload</button>
</form>
```

이 형식은 하나의 요청을 여러 파트로 나누어 텍스트나 파일을 함께 전송할 수 있다.

## `Context-Type` vs `Accept`

프론트엔드에서 흔히 헷갈리기 쉬운 `Context-Type`와 `Accept`의 차이에 대해 알아보자.

- `Context-Type` : 내가 지금 보내는 데이터의 타입은 이것이다.
- `Accept` : 나는 이런 타입의 응답을 받고 싶다.

```js
fetch("/api/todo", {
  method: "POST",
  headers: {
    "Content-Type": "application/json", // 보내는 데이터
    Accept: "application/json", // 받고 싶은 데이터
  },
  body: JSON.stringify({ title: "Buy milk" }),
});
```

> `+` 실무에서 자주 겪는 오류
>
> - 415 Unsupported Media Type
>
> 서버가 "나는 그 타입을 처리할 수 없어"라고 말하는 상황.  
> e.g. JSON을 보내면서 `Context-Type`을 `form-urlencoded`로 적음
>
> - CORS preflight에서 `Context-Type`이 영향  
>   `application/json`을 사용하는 요청은 브라우저가 preflight OPTIONS 요청을 보내도록 만든다. React/Next.js 프로젝트에서 서버 설정이 부족한 경우 종종 문제의 원이 되기도 한다.

## 결론

`Context-Type`는 프론트엔드와 서버가 데이터의 의미를 정확히 공유하기 위한 약속이다. REST API, 파일 업로드, 서버사이드 렌더링, 브라우저 렌더링, CORS까지 거의 모든 HTTP 기반 시스템이 `Context-Type`에 의존한다. `Context-Type`를 올바르게 설정하는 것은 단순한 문법 문제가 아니라, 데이터의 일관성과 보안, 정확한 파싱을 위한 필수 요소임을 기억하자.
