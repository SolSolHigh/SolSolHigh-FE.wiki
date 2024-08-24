### Axios 사용 컨벤션
- axios url은 `src/apis/axiosConfig.ts`에서 import한 도메인명, 엔드포인트명 등을 조합하여 명시합니다.
(현재는 api 명세서 합의가 되지 않았기에 엔드포인트 추가 정의, 수정 필요)
```ts
    const loginHandler = async () => {
      await api.post(REQUEST_DOMAINS.auth + "/login");
    };
```

<br/><br/>

### 컴포넌트 네이밍 컨벤션
- 컴포넌트는 항상 파스칼 케이스로 선언합니다.
- 컴포넌트 작성 시 기본적으로 `arrow function` 스타일로 작성합니다.
- children을 props로 포함시킬 경우 `React.ReactNode`로 타이핑합니다.

```ts
# 예시 컴포넌트 컨벤션

type TProps = {
 children: React.ReactNode;
}

const ExampleComponent = (props: TProps) => {

  return (
     <>{props.children}</>
  )
}
```

<br/><br/>

### 식별자 네이밍 컨벤션
- props로 전달되는 핸들러 함수는 `on`으로 시작합니다.
```ts
interface IProps {
  onClick: (event) => void;
}

function Component(props: IProps) {
  return <></>;
}

const Component = (props: TProps) => <></>;
```

<br/><br/>

- 상수는 스네이크 케이스를 활용해 대문자와 _ 를 사용해 선언합니다.

```ts
const THIS_IS_CONSTANT = 'string';
```

<br/><br/>

### 타입 작성 컨벤션
- 가능한 한, 대부분의 곳에서 명시적 타입 캐스팅을 사용합니다.
- `ssh-web` 프로젝트 내 모든 타입은 `/interfaces` 폴더 내에서 정의합니다. 
- 예외적으로, 재사용되지 않을 컴포넌트 타이핑은 컴포넌트 정의 파일에 작성하거나, 혹은 컴포넌트 작성 파일과 동일경로 내에서 type파일을 따로 빼서 작성해줍니다.
- 필요에 따라, interfaces 아래에 도메인별 폴더를 만들어 타입을 정의할 수 있습니다.

```
/interfaces
 ㄴapi.ts
 ㄴ/도메인1폴더
  ㄴindex.ts
  ...

```

<br/>

- Interface 선언은 접두사 `I`를 붙여 정의합니다.

```ts
interface IServer {
  title: string;
  value?: string;
}
```

<br/>

- type 선언은 접두사 `T`를 붙여 정의합니다.
```ts
type TServer = {
  title: string;
  value?: string;
}
```

<br/>

- enum 선언은 접두사 `E`를 붙여 정의합니다.
```ts
enum EResize = {
  MOB,
  TABLET,
  DESKTOP
}
```

<br/><br/>

### 스토리북 작성 컨벤션
- 각 컴포넌트의 스토리는 해당 컴포넌트 파일과 동일한 이름인, ComponentName.stories.tsx 형식으로 파일을 작성합니다.
- 컴포넌트에 대한 상세한 설명이 필요한 경우, 스토리가 위치한 디렉토리에서 ComponentName.mdx를 작성하여 컴포넌트에 대한 설명을 제공합니다.
- 스토리북 파일은 컴포넌트가 위치한 디렉토리에 위치합니다. 예를 들어, Button 컴포넌트의 스토리북 파일은 src/components/atoms/Button/Button.stories.tsx에 위치합니다.
```
/src/components/atoms
 ㄴ /Button
    ㄴ Button.stories.tsx
 ㄴ /Form
    ㄴ Form.stories.tsx

```

<br/><br/>

### 프로젝트 파일 구조
```
.
├── public/
│   └── assets
└── src/
    ├── ...
    ├── apis
    ├── atoms
    ├── components/
    │   ├── atoms
    │   ├── molecules
    │   └── organisms
    ├── hooks
    ├── interfaces
    ├── mocks
    ├── utils
    └── pages
```

<br/><br/>

### z-index 구조
tailwind 의 기준에 맞춰 0 ~ 50 사이에서 조정

- top-bar, nav : 30