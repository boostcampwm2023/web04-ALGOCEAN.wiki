
## 💡 ThemeProvider를 통해 전역으로 theme을 사용하기

**ThemeProvider**는 styled-component에서 기본 제공되는 컴포넌트이다.

ThemeProvider의 theme props에 원하는 theme 객체를 전달하게 되면 해당 theme 객체를 styled-component의 전역에서 사용할 수 있게 된다. 

이번 글을 통해 

1. `theme 객체`를 생성하고, 
2. ThemeProvider의 `theme props`의 타입을 지정한 후,
3. `ThemeProvider`에 ****theme 객체를 전달하여

**styled-component에서 전역으로 theme을 사용하는 방법**에 대해 알아보도록 하자.

## 1. theme 객체 생성

전역에서 사용하고 싶은 theme을 객체로 생성한다.

```jsx
/** theme.ts */

const color = {
	white : "#ffffff",
	black : "#000000",
};

const font = { 
	bold24 : "font-size: 24; font-weight: 700;";
	bold16 : "font-size: 16; font-weight: 700;";
};

export const theme = {
color : color,
font : font
}
```

## 2. ThemeProvider의 theme props 타입 선언

### 왜 theme props의 타입을 선언해야 하나요?

**theme을 잘못 작성하여 발생하는 에러를 방지하고 개발 효율성을 높이기 위해서**는 theme props의 타입을 선언해주는 것이 필요하다.

theme의 종류가 다양해질 경우 원하는 theme을 바로 기억해 내기 어려워 한참을 헤맬 수 있다. 또한 심한 경우 오타가 발생하여 에러가 발생할 수도 있다. theme props의 타입을 설정하면 컴파일 단계에서 잘못된 theme을 작성했음을 바로 알 수 있기 때문에 이와 같은 에러를 미연에 방지할 수 있다.

또한 특정 theme props의 타입을 선언하면 IDE의 자동 완성 기능을 통해 더욱 빠르게 theme 작성이 가능해진다.

이와 같은 이유로 **theme props의 타입을 지정하는 것이 매우 권장**된다.

### theme props 타입 선언 방법

```jsx
/** styled.d.ts */

import 'styled-components';

// 원하는 타입 선언
interface Color {
	white : "#ffffff";
	black : "#000000";
};
interface Font { 
	bold24 : "font-size: 24; font-weight: 700;";
	bold16 : "font-size: 16; font-weight: 700;";
};

// styled-component 모듈의 DefaultTheme의 타입을 재선언
declare module 'styled-components' {
export interface DefaultTheme{
	color : ColorTypes;
	font : FontTypes;
}
```

## 3. ThemeProvider 적용

styled-component에서 기본 제공되는 `<ThemeProvider />` 컴포넌트를 App의 최상단에 감싼 후, 해당 `<ThemeProvider />`에 상단에서 만들어두었던 theme을 props로 전달하면 해당 theme을 전역에서 사용할 수 있게 된다.

```jsx
/** App.ts */
import { ThemeProvider } from 'styled-component';
import { theme } from 'styles/theme';

function App() {
	return (
		<ThemeProvider theme={theme}> // App 컴포넌트의 최상단에 ThemeProvider 래핑
			<div className="App">
				...
			</div>
		</ThemeProvider/>
	)
};
```

## 4. styled-component에서 전역 theme 사용

```jsx
/** styled-component 파일 */
import styled from 'styled-component';

const StyledComponent = styled.div`
	color : ${(props) => props.**theme.color.white**}; // 전역에서 theme 객체 사용이 가능해진다.
	${({theme}) => theme.font.bold16}; // 구조 분해 할당도 사용 가능하다.
`
```