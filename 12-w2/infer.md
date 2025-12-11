# 타입스크립트의 infer 키워드에 대해서 설명해주세요.

## `infer`와 `extends`

우리가 라이브러리를 만들거나, 복잡한 상태 관리 로직을 짤 때 "이미 정의된 코드에서 특정 타입만 빼오고 싶다"는 생각을 하게 된다. 이 때, 타입을 수동으로 다시 적지 않고도 자동으로 추출해내는 기술이 `infer`이다.

### `extends` : 타입의 '포함 관계'를 묻는 질문

`infer`를 이해하기 위해서는 먼저 `extends`의 역할을 명확히 해야한다. 조건부 타입(`T extends U ? X : Y`)에서 `extedns`는 `T`가 `U`에 할당 가능한가(`T`가 `U`의 부분집합인가)라는 질문을 던지는 키워드이다. 이 질문이 선행되어야만, "맞다면 거기에서 타입을 하나 꺼내온다(infer)"라는 명령이 가능해진다.

### `infer` : 타입 구멍에서 데이터 '추출'하기

`infer`는 영어 단어 뜻 그대로 '추론하다'라는 의미로, 조건부 타입의 `extends`절 안에서만 사용할 수 있는 특수 키워드이다. "내가 여기 타입을 정확히는 모르겠는데, 타입스크립트 네가 보고 뭔지 알아맞춰서 변수처럼 써줘"라고 요청하는 것이다.

### 예시

- 예시 1: Promise의 결과 타입만 쏙 빼오기

`Promise<string>`에서 `string`만 가져오고 싶을 때 `infer`를 사용할 수 있다.

```js
// T가 Promise 형태라면, 그 안의 타입을 R로 추론해라
type UnpackPromise<T> = T extends Promise<infer R> ? R : T;

type StringType = UnpackPromise<Promise<string>>; // string
type NumberType = UnpackPromise<number>;           // number (Promise가 아니므로 그대로 반환)
```

- 예시 2: 함수의 첫 번째 인자 타입 알아내기
  리액트에서 고차 컴포넌트(HOC)를 만들거나 이벤트 핸들러를 다룰 때 유용

```js
type GetFirstArgument<T> = T extends (arg1: infer A, ...args: any[]) => any ? A : never;

function greeting(name: string, age: number) {
  return `Hello ${name}`;
}

// greeting 함수의 첫 번째 인자인 'string' 타입을 자동으로 알아냄
type FirstArg = GetFirstArgument<typeof greeting>; // string
```

### 왜 `infer`를 알아야 할까?

- 중복 제거 (DRY): 함수의 리턴 타입이 바뀌었을 때, 그 타입을 사용하는 모든 곳의 타입을 수동으로 고칠 필요가 없다. `ReturnType<typeof 함수>`를 쓰면 자동으로 동기화되기 때문이다.

- 라이브러리 대응: 우리가 직접 만든 코드가 아닌 외부 라이브러리의 복잡한 객체 안에서 특정 내부 타입을 꺼내어 써야 할 때 유일한 해결책이 된다.

- 안전한 추론: 직접 as any를 써서 타입을 강제하는 대신, 타입스크립트의 엔진이 직접 논리적으로 추론하게 함으로써 타입 안정성을 유지한다.
