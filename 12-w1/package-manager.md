# 패키지 매니저 `pnpm`과 `Yarn Berry`에 대해 설명해주세요.

## 패키지 매니저

패키지 매니저는 프론트엔드 프로젝트의 '심장'과 같다. 프로젝트가 커지고 모노레포(Monorepo)가 대세가 되면서 `npm`의 비효율성이 큰 고통으로 다가왔고, 그 대안으로 등장한 것이 `pnpm`과 `Yarn Berry`이다.

> 모노레포(Monorepo)란?
>
> 모노레포(Monorepo)란 mono(단일) + repository(저장소)의 합성어로, 여러 개의 프로젝트(패키지)를 하나의 Git 저장소 안에서 함께 관리하는 방식을 의미한다.

과거 `npm`과 `Yarn v1(Classic)`이 지배하던 시절, 다음과 같은 문제점이 있었다.

- 프로젝트가 10개가 있따면 똑같은 react 라이브러리를 10번 복사해서 각자의 node_modules에 저장했다. 용량 뿐만 아니라 설치 속도 또한 매우 느렸다.

- node_modules 폴더가 너무 복잡해지다 보니, 이를 평탄화(Flattening)하는 과정에서 설치하지 않은 패키지를 사용할 수있게 되는 기이한 현상(유령 의존성)이 발생했다.

이러한 구조적 결함을 해결하기 위해 탄생하였다.

> 유령 의존성(Phantom Dependency)이란?
>
> `package.json`에 명시하지 않은 라이브러리를 코드에서 `import`해서 쓸 수 있는 현상이다.
>
> e.g. 나는 A라는 라이브러리만 설치했는데, A가 내부적으로 B 라이브러리를 의존한다. npm/Yarn v1은 중복방지를 위해 A와 B를 모두 최상위 node_modules로 끌어올린다.(Hoisting) 이 경우, 개발자가 코드에서 `import B from 'B'를 작성해도 작동이 된다. 이후에 A가 업데이트되어서 B를 사용하지 않게 되면 B를 찾을 수 없다며 빌드 에러가 발생한다.
>
> 해당 문제에 대한 `pnpm`과 `Yarn Berry`의 접근
>
> `pnpm`: node_modules를 만들긴 하지만, **심볼릭 링크(Symbolic Link)**를 이용해 구조를 엄격하게 제한한다. 내가 설치한 패키지만 최상위에 보이고, 하위 의존성은 숨겨진 폴더(.pnpm) 깊은 곳에 있어 직접 접근이 불가능하다.
>
> `Yarn Berry` (PnP): 아예 node_modules 폴더 자체를 없애버린다. 접근할 물리적 경로를 없애버리는 것이다.

## `pnpm`과 `Yarn Berry`

### `pnpm`

pnpm은 npm에 비해 성능과 디스크 효율성을 개선한 패키지 매니저이다. node_modules를 만들긴 하나, 하드 링크와 심볼릭 링크를 활용해 해당 패키지의 링크만 참조하도록 하며 구조를 엄격하게 저한한다.
pnpm은 `content-addressable store`라는 전역 저장소에 패키지를 보관한 후, 각 프로젝트에서는 하드 링크와 심볼릭 링크를 활용해 해당 패키지의 링크만 참조하도록 한다. 이로 인해 동일한 패키지를 여러 프로젝트에서 공유할 수 있어 설치 속도가 크게 향상되고 스토리지 용량이 줄어든다.

> **동작 메커니즘 (Content-addressable Store)** > `Global Store`: 컴퓨터 어딘가(예: ~/.pnpm-store)에 패키지 파일을 딱 한 번만 저장합니다.
>
> `Hard Link`: 프로젝트 내부에는 파일을 복사하는 게 아니라, 원본 파일을 가리키는 하드 링크를 생성합니다. (용량 차지 0에 가까움)
>
> `Symbolic Link`: 의존성 구조를 만들 때는 바로가기(심볼릭 링크)를 통해 연결합니다.
>
> pnpm은 node_modules가 존재하기 때문에, 기존 도구들(VSCode, Webpack 등)과 호환성이 좋다.
>
> => 가장 안전하고 도입 장벽이 낮은 모던 패키지 매니저

### `Yarn Berry`

Yarn Berry는 Yarn의 2.0 버전 이상을 가리키며, `PnP(Plug'n'Play)` 와 `Zero Install`을 도입하여 패키지 관리 방식을 개선한 패키지 매니저이다.

> `Zero Install (제로 인스톨)`
>
> 의존성 패키지들이 .yarn/cache 폴더 안에 압축 파일(Zip)로 저장된다. 용량이 매우 작아지므로, 이 폴더를 통째로 Git에 커밋한다.

> `PnP (Plug'n'Play)`
>
> 기존 node_modules 폴더를 없애고 `.pnp.cjs`라는 지도 파일을 이용하여 의존성을 관리한다. `.pnp.cjs`에는 패키지의 위치와 의존성 정보들이 완전하게 기술되어 있어 패키지를 찾는 과정이 효율적이고 정확하게 이뤄진다. 특정 파일을 찾을 때 파일 시스템을 탐색하는 것이 아닌, `.pnp.cjs` 파일 안의 JSON 데이터를 통해 어떠한 zip 파일(제로 인스톨) 안에 있는지 알려준다.
>
> => git clone 받자마자 yarn install 없이 바로 yarn start가 가능합니다. CI/CD 파이프라인에서 '패키지 설치' 단계가 사라져 배포 속도가 획기적으로 빨라집니다.

## pnpm과 yarn berry의 단점은 없나요?

### pnpm의 단점

- 일부 호환성 문제: 일부 오래된 라이브러리나 도구(React Native 등)는 심볼릭 링크 구조를 이해하지 못해 에러가 발생할 수 있다. (이 경우 shamefully-hoist=true 옵션으로 억지로 npm처럼 동작하게 만들어야 한다.)

- 도커(Docker) 설정: 도커 빌드 시 글로벌 스토어와 프로젝트 경로 간의 마운트 설정을 신경 써야 캐시 효율을 낼 수 있다.

### Yarn Berry의 단

- 높은 진입 장벽 (PnP 호환성): node_modules가 없기 때문에 Typescript, VSCode, ESLint 등이 패키지를 못 찾는다. 이를 위해 별도의 SDK를 설치하고 Editor 설정을 해줘야 한다. (e.g. ZipFS 등)

- 패키지 호환성: 라이브러리 개발자가 node_modules 경로를 하드코딩해서 참조하는 경우, Yarn Berry에서는 작동하지 않는다. 이때는 packageExtensions 설정을 통해 사용자가 직접 패치(Patch)하는 번거로운 작업이 필요하다.

- Git 저장소 크기 증가: Zero Install을 쓰면 바이너리 파일(Zip)들이 Git에 올라가므로 저장소 크기가 커진다. LFS 설정 등을 고려하지 않으면 Git이 무거워질 수 있다.
