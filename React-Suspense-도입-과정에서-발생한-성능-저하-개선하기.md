## 로딩 기능을 도입했을 때 발생한 문제점

알고션 페이지는 SPA (Single Page Application) 특성상 <br/>
데이터 fetching으로 인해 화면이 깜빡이는 것을 막기 위해 로딩 상태에서는 로딩 화면을 보여줍니다.

<br/>

이러한 로딩 상태를 제어하는 로직은 아래 코드와 같이 조건문을 통한 **명령형 프로그래밍 방식**으로 작성되었습니다.

<br/>

이는 고질적인 명령형 프로그래밍 방식의 문제로 이어졌습니다.<br/>
바로 상황이 다양해 질수록 코드가 점점 지저분해지고 복잡해 진다는 것이었습니다.

<br/>

```jsx
// 당시의 컴포넌트의 로직을 간략하게 정리한 예시
const MyComponent = () => {
  const [isLoading, setIsLoading] = useState(false);
  const [data, setData] = useState(null);

  const updateData = async () => {
    if (isLoading) return;

    setIsLoading(() => true);
    const data = await getServerData();
    setData(() => data);
    setIsLoading(() => false);
  };

  useEffect(() => {
    updateData();
  }, []);

  return (
    <>
      {isLoading && <Loading />}
      {!isLoading && !!data && <ChildComponent data={data} />}
    </>
  );
};
```

현재 코드에서 데이터 fetching 로직을 하나만 더 추가해도 아래 코드와 같이 이렇게나 복잡해 집니다.

```jsx
// 25줄에서 40줄로 늘어나는 매직.. 😱
const MyUnhappyComponent = () => {
  const [isLoading1, setIsLoading1] = useState(false);
  const [data1, setData1] = useState(null);

  const [isLoading2, setIsLoading2] = useState(false);
  const [data2, setData2] = useState(null);

  const updateData1 = async () => {
    if (isLoading1) return;

    setIsLoading1(() => true);
    const data = await getServerData1();
    setData1(() => data);
    setIsLoading1(() => false);
  };

  const updateData2 = async () => {
    if (isLoading2) return;

    setIsLoading2(() => true);
    const data = await getServerData2();
    setData2(() => data);
    setIsLoading2(() => false);
  };

  useEffect(() => {
    updateData1();
    updateData2();
  }, []);

  return (
    <>
      {isLoading1 && <Loading />}
      {!isLoading1 && data1 && <ChildComponent data={data1} />}
      {isLoading2 && <Loading />}
      {!isLoading2 && data2 && <ChildComponent data={data2} />}
    </>
  );
};
```

실제로 당시 알고션 페이지는 실제 동작하는 컴포넌트 특성상 예시보다 훨씬 더 지저분하고 복잡한 로직을 가지고 있었습니다.

앞으로 페이지 기능이 확장되는 것을 고려해 봤을 때 데이터 fetching 기능이 추가될수록 로딩 상태를 관리하는 로직은 **해저 3만리** 마냥 깊어질 것이 확실했으며, 이는 결국 유지보수에 큰 문제가 되리라 판단했습니다.

따라서 로딩과 관련된 로직을 컴포넌트와 분리하여 선언적으로 다루기 위해 Suspense를 도입하기로 결정했습니다.

## Suspense란?

Suspense는 Suspense 컴포넌트 내부에서 발생한 Promise를 catch하여, 해당 Promise가 resolve 되기 전까지 컴포넌트의 렌더링을 잠시 멈추고 대체 컴포넌트를 보여줄 수 있게 해주는 기능을 제공합니다. 

이러한 Suspense의 특성과 데이터를 fetching하는 동안 Promise를 throw하는 비동기 데이터 관리 라이브러리를 함께 이용하면 선언적으로 로딩 로직을 구현할 수 있게 됩니다.

## Suspense 도입 방법

React Suspense와 React-Query를 이용하여 다음과 같이 로딩 로직을 분리했습니다.

> React v.18 이상, React-Query v5 버전
> 
- **왜 React Query?**

```jsx
// 많이 깔끔해졌죠?
const MySuspenseComponent = () => {
  const { data: data1 } = useSuspenseQuery({
    queryKey: ["DATA_1"],
    queryFn: getServerData,
  });

  const { data: data2 } = useSuspenseQuery({
    queryKey: ["DATA_2"],
    queryFn: getServerData,
  });

  return (
    **<Suspense fallback={<Loading />}>**
      <ChildComponent data={data1} />
      <ChildComponent data={data2} />
    **</Suspense>**
  );
};
```

React-Query에서 기본 제공되는 메서드로 데이터 fetching 로직을 구현한 후, 로딩 처리가 필요한 컴포넌트 상단에 선언적으로 Suspense를 감싸주어 데이터를 fetching이 이루어지는 동안 Suspense가 알아서 로딩 화면을 보여주게 됩니다. 

이렇게 Suspense에 로딩과 관련된 로직을 위임하면 컴포넌트는 아무리 데이터 fetching이 많아지더라도 더 이상 로딩 상태 로직이 복잡해 질까봐 걱정하지 않아도 됩니다. 즉 **완전한 관심사 분리가 이루어지면서 개발 효율성이 증가하게 됩니다.**

- 코드가 늘어지는 것을 과감하게 빼자.
- 긴 코드가 스파게티로 바뀌게 효과를 주자
- 복잡한 코드를 관리하게 쉽게 바꿨다.
- Suspense에 대한 한줄 설명이 잘 와닿지 않았다. Suspense를 딱 짚고 넘어가면 좋을 것 같다.
- 수박 껍질 느낌이 있다.
- 3분 12초

## Suspense로 인한 Waterfall 해결하기

위와 같이 Suspense를 통해 로딩 로직을 선언적으로 분리 하는데는 성공했으나  데이터 fetching이 동기적으로 발생하는 Waterfall 현상이 일어났으나, 시간 관계상 해당 문제를 해결한 과정은 저희 팀 노션에서 확인해주시길 바란다.

### Waterfall 문제 해결

## Suspense 도입 결과

이렇게 Suspense를 통해 명령형 로딩 로직을 선언형으로 변경하여 컴포넌트 로직이 필요 이상으로 복잡해지는 것을 미연에 방지하고 코드 가독성을 증가하여 개발의 유지보수성을 크게 높일 수 있었다.