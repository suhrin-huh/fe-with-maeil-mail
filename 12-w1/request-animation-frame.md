# requestAnimationFrame에 대해서 설명해주세요.

## `requestAnimationFrame()`

`requestAnimationFrame() (이하 rAF)`은 브라우저의 화면 갱신 주기에 맞춰 콜백함수를 실행하도록 요청하는 API다. 이를 통해 애니메이션을 보다 부드럽게 렌더링하고 성능을 최적화할 수 있다.

## ``requestAnimationFrame()`의 목적

`rAF`의 목적은 애니메이션을 위한 프레임 렌더링을 브라우저의 화면 갱신 속도에 맞추는 것이다. 브라우저는 화면의 프레임을 1초당 60번(60fps)이나 120번(120fps) 갱신하는 것이 일반적인데, `rAF`은 이러한 갱신 주기에 맞춰 콜백을 실행해준다. 이를 통해 브라우저가 최적의 시점에 프레임을 렌더링하도록 보장하여 부드러운 사용자 경험을 제공하고, 불필요한 연산을 줄일 수 있다.

### 예시

```js
const animate = () => {
  if (일정 시간이 지나면) {
    return;
  }

  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

### Q. `setTimeout()`이나 `setInterval()`을 사용해도 일정한 간격으로 함수를 실행할 수 있지 않나요?

**A. No**
애니메이션의 본질은 눈속임이다. 정지된 이미지를 아주 빠르게 교체해서 움직이는 것처럼 보이게 만드는 것이다. 사람의 눈이 '부드럽다'고 느끼는 기준은 보통 1초에 60장의 장면을 보여줄 때이다. 즉, 브라우저는 약 16.6ms 마다 한 번씩 화면을 새로 그려야 한다. 그런데 `setTimeout()`은 함수의 인자에 명시한 시간에 정확히 맞게 실행된다는 보장이 없다. JS는 싱글 스레드 언어이기 때문에, 앞선 작업(Call Stack)이 길어지면 콜백 함수의 실행은 계속 뒤로 밀린다.

더 큰 문제는 `화면 주사율(V-Sync)`과의 불일치이다. 브라우저가 막 화면을 그릴 준비를 마쳤는데, `setTimeout()`이 아주 조금 늦게 실행되어 DOM을 바꾼다 가정해보자. 이미 "이번 프레임 그리기" 버스가 떠난 뒤라면, 변경 사항은 다음 버스(다음 프레임)까지 기다려야 한다. 이로인해 한 프레임이 건너뛰어지는 현상을 `프레임 드롭(Frame Drop, 또는 쟁크(Jank))`이라 부르며, 사용자 눈에는 화면이 끊겨 보이데 된다.

### `requestAnimationFrame()`를 활용한 렌더링 파이프라인의 동기화

`rAF`은 단순히 "반복 실행"을 하는 도구가 아니다. 브라우저에게 "브라우저야, 다음번에 화면을 새로 그릴(Repaint) 때 내 코드도 같이 끼워줘."라고 말하는 것과 같다. 따라서 실행 타이밍이 브라우저의 렌더링 파이프라인(Rendering Pipeline)안에 포함된다.

- 동기화 : 모니터가 화면을 갱신하는 신호(V-Sync)에 맞춰 자바스크립트 실행을 정확히 동기화한다. 여러 주사율의 디스플레이에서 최적의 타이밍을 찾아 실행된다.

* 백그라운드 탭이나 `hidden` 상태일 때는 실행을 중지한다는 장점이 있다. 이는 사용자의 배터리 수명과 시스템 리소스 절약에 도움이 된다.

- 병햡 : `rAF` 내에서 여러 DOM 스타일을 변경해도, 브라우저는 이를 모아서 한 번의 Reflow와 Repaint로 처리한다.(Layout Thrashing 방지)

## Q. `requestAnimationFrame()` 콜백은 태스크 큐에서 관리되나요?

`rAF`의 콜백은 태스크 큐나 마이크로태스크 큐와는 다른 곳에서 관리된다.

- 일반적인 순서 : Task 0> Microtasks -> [Render Steps]이다.
- [Render Steps] 내부 : `rAF` -> Style -> Layout -> Paint

`rAF`는 브라우저가 화면을 칠하기(Paint) 바로 직전에 실행됨을 보장받으며, 위와 같은 단계를 거친다.

반면에 `setTimeOut`은 렌더링과 상관없이 실행되어 불필요한 레이아웃 계산을 유발할 수 있다.

## 추가 정리

### 프레임 기반 vs 시간 기반

```js
const element = document.getElementById("box");
let startTimestamp = null;
const duration = 2000; // 애니메이션 지속 시간 (2초)
const distance = 500; // 이동 거리 (500px)

// rAF는 콜백 함수에 현재 시간(timestamp)을 인자로 자동으로 넘겨줍니다.
function step(timestamp) {
  if (!startTimestamp) startTimestamp = timestamp;

  // 경과 시간 계산
  const progress = timestamp - startTimestamp;

  // 진행률 (0.0 ~ 1.0) 계산: 최대 1을 넘지 않도록 Math.min 사용
  const ratio = Math.min(progress / duration, 1);

  // 실제 이동 거리 계산 (진행률 * 목표 거리)
  // 60Hz든 144Hz든 '2초 동안 500px 이동'은 동일하게 유지됩니다.
  element.style.transform = `translateX(${ratio * distance}px)`;

  // 목표 시간(2초)에 도달하지 않았다면 다음 프레임 요청
  if (progress < duration) {
    requestAnimationFrame(step);
  } else {
    // 애니메이션 종료 후 정리 작업
    console.log("Animation Complete");
  }
}

requestAnimationFrame(step);
```

위와 같은 코드는 사용자의 모니터 주사율에 상관없이 애니메이션 속도가 일정하다. 또한 `transform` 속성을 사용하여 리플로우(Reflow)를 피하고 GPU 가속을 유도한다.

### 주의할 점

- `rAF`를 사용하여 '서버에 1초마다 데이터를 요청하는 로직'이나 '타이머 카운트다운'을 만들면 안 된다. 대신 `Worker`나 `setInterval`을 사용해야 한다. `rAF`는 오직 **화면 렌더링**에 관련된 작업에만 사용해야 한다.

- `rAF` 콜백 함수 내부에서 복잡한 계산을 수행할 경우, 계산 시간이 길어져 프레임이 밀리게 된다. 따라서 이러한 로직은 `Web Worker`로 분리한다.

- `setTimeout`에 `clearTimeout`이 있듯이, `rAF`에도 `cancelAnimationFrame`이 있다. SPA에서 컴포넌트가 언마운트(Unmount)될 때, 실행 중인 애니메이션을 취소해주지 않으면 메모리 누수나 에러가 발생할 수 있다.
