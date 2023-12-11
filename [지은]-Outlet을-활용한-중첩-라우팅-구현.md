## Outlet이란?

**Outlet**은 라우터가 중첩된 경우에 사용되는 특별한 역할을 하는 React 컴포넌트이다. 중첩된 라우트 구조에서 하위 라우트들이 렌더링될 위치를 지정하는 역할을 한다.

Outlet은 기본적으로 React Router의 `Router 컴포넌트` 안에서 사용되며, 여러 `Route` 중에서 첫 번째로 매칭되는 라우트만을 렌더링한다.

### 중첩 라우팅이란?

라우팅을 트리 구조로 작성하는 패턴이다. 중첩 라우팅을 통해 반복되는 UI의 불필요한 렌더링을 방지하거나, 특정 페이지들을 논리적으로 그룹화 할 때 유용하다.

## Outlet을 사용하는 이유

1. **가독성 향상**
    
    중첩된 라우트의 렌더링 위치를 명시적으로 지정하여 코드의 가독성을 높일 수 있음
    
2. **모듈성 증가**
    
    중첩된 라우팅 부분을 제외한 다른 부분은 해당 컴포넌트 외부에서 관리되기 때문에
    모듈성이 증가하고 코드의 복잡성이 감소함
    
3. **재사용성 증가**
    
    중첩된 라우트가 위치할 공간을 미리 정의하여 컴포넌트를 재사용하기 용이해짐
    
4. **중첩된 레이아웃 관리**
    
    각 레이아웃이 자체적인 Outlet을 가질 수 있어서 레이아웃 간에 구조를 더욱 유연하게 조절할 수 있음
    

## 중첩 라우팅 & Outlet 적용 사례

### 기존 코드

```jsx

function App(){
	return (
		<Router>
			// 라우팅 별 특정 컴포넌트에 대한 랜더링 여부를 결정하기 힘들다.
			<MainHeader />
			<MainNav />
		  <Routes>
		    <Route path="/" element={<div>root</div>} />
		    <Route path="/quest" element={<div>quest</div>} />
		  </Routes>
		</Router>
	)
*}*
```

### 중첩 라우팅 적용

```jsx
// 중첩 라우터 구현
const router = createBrowserRouter([
  {
    path: '/',
    element: <Root />,
    errorElement: <h1>404 : Page Not Found</h1>,
    children: [
      {
        path: '',
        element: <Main />,
      },
      {
        path: 'question/create',
        element: <QuestionCreate />,
      },
    ],
  },
]);

// 한결 간단해진 App 구조
function App() {
  return <RouterProvider router={router} />;
}
```

그리고 정확한 원인은 알 수 없지만, 랜더링 속도도 개선되었다.

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/b4844f7a-1de4-4c7b-a9ca-ba93d606df62)

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/341b336a-db62-4e07-8096-a08b259323ef)

