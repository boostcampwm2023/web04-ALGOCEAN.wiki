React-Query는 React 에서 `서버 상태 가져오기`, `캐싱`, `동기화 및 업데이트`를 매우 간편하게 만들어주는 라이브러리이다. 

### react-query의 주요 기능

- 캐싱 및 자동 재요청 : API 요청 결과를 캐싱하고, 필요할 때 자동으로 재요청한다. 이로 인해 성능 향상, 응답 시간 감소, 리소스 절약.
- 클라이언트 데이터와 서버 데이터의 분리: 서버 데이터를 클라이언트 데이터와 분리함으로써 전체 애플리케이션의 데이터 관리를 더 효율적으로 구조화, 유지 보수 용이.
- 비동기 데이터 처리 간소화  : 비동기 작업과 관련된 복잡한 로직을 간소화.

### 적용 방법

`npm i @tanstack/react-query`

```jsx
// app.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

const App = () => {
	return(
		<QueryClientProvider client={queryClient}>
			...
	
		</QueryClientProvider>
	)
};
```

위와 같이 패키지 설치 후, QueryClientProvider로 전체를 감싸주면 된다.

### useQuery

데이터를 가져오고 캐시에 저장된 데이터를 반환하거나 새로운 데이터를 요청한다.

**Parameter**

- `queryKey` (배열)
    
    쿼리를 식별하는 unique한 키값. 이 키는 캐시에 사용된다.
    
- `queryFn` (함수)
    
    데이터를 가져오는 비동기 함수.
    
- `options`
    
    쿼리의 추가적인 설정을 담은 객체.
    
    - retry: 실패한 쿼리를 재시도하는 횟수 설정.
    - enabled: 쿼리를 처음부터 활성화할지 여부 결정. 
    기본값은 true이며, false로 설정하면 초기 렌더링 시에 데이터를 요청하지 않음.
    - staleTime: 데이터가 fresh→stale 상태로 변경되는데 걸리는 시간. 데이터가 fetch 되고 나서 staleTime이 지나지 않았다면 unmount 후 mount 되어도 fetch가 일어나지 않는다.
    - gcTime: 쿼리가 캐시에 저장된 데이터를 유지하는 기간
    - refetchOnWindowFocus: 윈도우가 포커스를 얻었을 때 자동으로 데이터를 다시 가져올 지 여부를 지정
    - refetchOnMount: 컴포넌트 마운트가 발생한 경우 데이터를 다시 가져올 지 여부를 지정
    - refetchOnReconnect: 네트워크 재연결이 발생한 경우 데이터를 다시 가져올 지 여부를 지정
    

## staleTime vs gcTime

### staleTime : 데이터가 만료되어도 해당 데이터를 사용하고 UI를 갱신하지 않을 기간을 설정. 만료된 데이터를 사용하는 동안 백그라운드에서는 새로운 데이터를 가져와 갱신

- **`staleTime`**은 캐시된 데이터가 **`stale`** 상태로 유지되는 시간을 나타냅니다.
- 긴 시간으로 설정하면 캐시된 데이터를 오랫동안 사용할 수 있지만, 최신 데이터를 더 오랫동안 반영하지 않을 수 있습니다.
- 짧게 설정하면 더 빠르게 최신 데이터를 반영하지만, 캐시를 자주 갱신해야 하는 부하가 있을 수 있습니다.

### gcTime : 데이터가 캐시에 저장된 상태를 유지하는 기간을 설정.

- **`gcTime`**은 가비지 컬렉션 주기를 나타냅니다.
- 긴 주기로 설정하면 가비지 컬렉션이 자주 발생하지 않아 애플리케이션 성능에 도움이 될 수 있지만, 캐시된 데이터가 오랫동안 유지될 수 있습니다.
- 짧게 설정하면 자주 가비지 컬렉션이 발생하여 캐시된 데이터가 빠르게 정리되지만, 이는 성능에 영향을 미칠 수 있습니다.
- **`gcTime`**은 사용하지 않는 데이터를 정리하는 주기를 나타냅니다. 이는 캐시된 데이터가 아닌 사용하지 않는 데이터를 정리하는 역할입니다.

```jsx
const fetchDataFunction = async () => {
  const response = await fetch('https://api.example.com/data');
  const data = await response.json();
  return data;
};

const { data, isLoading } = useQuery({queryKey: ['myQueryKey'], queryFn: fetchDataFunction, gcTime: 30000});
```

useQuery 적용 예시

<details>
<summary>적용 전</summary>

```jsx

const PAGINATION_SPLIT_NUMBER = 10;

const QuestionSearchPage = () => {
  const navigate = useNavigate();
  const location = useLocation();
  const queryParams = new URLSearchParams(location.search);
  const searchQuery = queryParams.get('query') as string;
  const page = Number(queryParams.get('page')) || 1;

  const [questionListData, setQuestionListData] = useState<
    ItemData[] | undefined
  >(undefined);
  const [wholePageCount, setwholePageCount] = useState<number | null>(null);

  const getQuestionListData = async () => {
    const { questions, totalPage } = await getQuestionList({
      page: page,
      title: searchQuery,
    });
    setQuestionListData(questions);
    setwholePageCount(totalPage);
  };

  useEffect(() => {
    getQuestionListData();
  }, [searchQuery, page]);

  return (
	    ...
        <QuestionList questionListData={questionListData} />
        {!!wholePageCount && (
          <Pagination
            wholePageCount={wholePageCount}
            currentPage={page}
            handleCurrentPage={handleCurrentPage}
            splitNumber={PAGINATION_SPLIT_NUMBER}
          />
       ...
  );
};

export default QuestionSearchPage;
```
</details>
    
<details>
<summary>적용 후</summary>

   ```jsx
...

const PAGINATION_SPLIT_NUMBER = 10;

const QuestionSearchPage = () => {
  const navigate = useNavigate();
  const location = useLocation();
  const queryParams = new URLSearchParams(location.search);
  const searchQuery = queryParams.get('query') as string;
  const page = Number(queryParams.get('page')) || 1;

  const getQuestionListData = async () => {
    return await getQuestionList({ page: page, title: searchQuery });
  };

  const { data: questionListData } = useQuery({
    queryKey: ['questionList', searchQuery, page],
    queryFn: getQuestionListData,
    staleTime: 10 * 1000,
    gcTime: 30 * 1000,
    placeholderData: keepPreviousData,
  });

  const wholePageCount = questionListData?.totalPage || 0;

  return (
			   ...
        {questionListData && (
          <>
            <QuestionList questionListData={questionListData.questions} />
            {!!wholePageCount && (
              <Pagination
                wholePageCount={wholePageCount}
                currentPage={page}
                handleCurrentPage={handleCurrentPage}
                splitNumber={PAGINATION_SPLIT_NUMBER}
              />
            )}
          </>
        )}
      ...
  );
};

export default QuestionSearchPage;
```
</details>
    

### useMutation

데이터를 업데이트하고, 성공 또는 실패에 따른 상태를 관리한다.

**Parameter**

- `queryFn`
    
    데이터를 업데이트하는 비동기 함수.
    
- `options`
    
    쿼리의 추가적인 설정을 담은 객체.
    
    - retry: mutate 함수 실행 중에 오류가 발생하였을 때 재시도할 횟수 설정.
    - onSuccess: mutation 성공 했을 때 실행하는 콜백 함수
    - onError: mutation 과정에서 오류 발생 했을 때 실행하는 콜백 함수

```jsx
const updateDataFunction = async () => {
  const response = await fetch('https://api.example.com/update', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(newData),
  });

  const updatedData = await response.json();
  return updatedData;
};

const { data, error, mutate, mutateAsync } = useMutation({mutationFn: updateDataFunction});
```

### 주의사항

게시글에 정보를 받아오는 queryKey가 questionList인 쿼리가 있다고 가정하자.

예를 들어, 게시글을 작성한 후에는 **`questionList`** 쿼리에 대한 데이터가 변경될 것이지만, 기본적으로 React Query는 캐시를 사용하여 데이터를 제공하므로 이전의 데이터가 유지될 수 있습니다. 따라서 해당 쿼리를 무효화하고, 해당 쿼리를 다시 실행하여 새로운 데이터를 가져오게 함으로써 UI를 갱신해야한다.

```jsx
queryClient.invalidateQueries(['questionList'])
```

위의 코드를 통해 key값이 questionList인 쿼리를 무효화 할 수 있다.

useMutation 적용 예시

<details>
<summary>적용 전</summary>

```tsx
...
const POLLING_INTERVAL = 20000;

const QuestionCreationPage = () => {
  const navigate = useNavigate();
  // draft ID 가져오기
  const location = useLocation();
  const locationData = location.state?.id || null;

	... 

  // 폼 제출 핸들러
  const handleSubmit = async (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    const createQuestionData = preprocessData();
    try {
      await createQuestionAPI(createQuestionData);
      navigate('/');
    } catch (error: any) {
      if (error.response) {
        // 서버 응답이 있는 경우 (오류 상태 코드 처리)
        if (error.response.status === 400) {
          console.error('Bad Request:', errorresponse.data);
        } else {
          console.error('Server Error:', error.response.data);
        }
      } else {
        // 서버 응답이 없는 경우 (네트워크 오류 등)
        console.error('Error creating question:', error.message);
      }
      throw error;
    }
  };

  // 임시글 저장 처리
  const [pollingIntervalId, setPollingIntervalId] = useState<
    number | undefined
  >(undefined);

  const handleFocus = () => {
    // 폴링 시작
    const intervalId = setInterval(async () => {
      const putQuestionData = preprocessData();
      await putDraftQuestionAPI(putQuestionData);
    }, POLLING_INTERVAL);
    setPollingIntervalId(intervalId);
  };
  const handleBlur = () => {
    // 폴링 취소
    clearInterval(pollingIntervalId);
    setPollingIntervalId(undefined);
  };

  return (
    ...
  );
};

export default QuestionCreationPage;
```
</details>


   
    

<details>
<summary>적용 후</summary>

   ```tsx
...

const POLLING_INTERVAL = 20000;

const QuestionCreationPage = () => {
  const navigate = useNavigate();
  // draft ID 가져오기
  const location = useLocation();
  const locationData = location.state?.id || null;

	...

  const queryClient = useQueryClient();

  const postQuestion = async () => {
    const createQuestionData = preprocessData();
    return await createQuestionAPI(createQuestionData);
  };
  // 질문 등록
  const { mutate: createQuestion } = useMutation({
    mutationFn: postQuestion,
    onSuccess: () => {
      // 성공적인 뮤테이션 후 'questionList' 쿼리를 무효화하고 UI를 다시 불러온다.
      queryClient.invalidateQueries({ queryKey: ['questionList'] });
      navigate('/');
    },
    onError: (error: any) => {
      if (error.response) {
        // 서버 응답이 있는 경우 (오류 상태 코드 처리)
        if (error.response.status === 400) {
          console.error('Bad Request:', error.response.data);
        } else {
          console.error('Server Error:', error.response.data);
        }
      } else {
        // 서버 응답이 없는 경우 (네트워크 오류 등)
        console.error('Error creating question:', error.message);
      }
    },
  });

  // 폼 제출 핸들러
  const handleSubmit = async (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    createQuestion();

  // 임시글 저장 처리
  const putDraft = async () => {
    const putQuestionData = preprocessData();
    return await putDraftQuestionAPI(putQuestionData);
  };

  const { mutate: putDraftQuestion } = useMutation({
    mutationFn: putDraft,
    onError: () => console.error('실패'),
  });

  const [pollingIntervalId, setPollingIntervalId] = useState<
    number | undefined
  >(undefined);

  const handleFocus = () => {
    // 폴링 시작
    const intervalId = setInterval(async () => {
      putDraftQuestion();
    }, POLLING_INTERVAL);
    setPollingIntervalId(intervalId);
  };
  const handleBlur = () => {
    // 폴링 취소
    clearInterval(pollingIntervalId);
    setPollingIntervalId(undefined);
  };

  return (
    ...
  );
};

export default QuestionCreationPage;
```
    
</details>

## React-Query-Devtools

애플리케이션에서 사용중인 React-Query 인스턴스의 상태와 정보를 시각적으로 확인할 수 있는 도구.

캐시된 쿼리, 뮤테이션, 캐시 상태 등에 대한 정보를 쉽게 모니터링하고 디버깅할 수 있다.

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/165327aa-e943-4157-8c80-f9ec46751c17)

https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/dffb0e17-1fc8-4cba-8f55-b19eb3e11d28

> useQuery를 사용해서 데이터를 캐싱해서 staleTime 동안은 새로운 API 호출을 하지 않고, UI에는 캐시된 데이터를 사용하여 빠르게 렌더링합니다. 
따라서 페이지를 3페이지에서 6페이지로 갔다가 다시 3페이지로 이동하였을 때 staleTime이 지나지 않았다면 API를 호출하지 않고 캐시된 데이터를 사용해서 UI를 구축하는 것을 영상에서 확인할 수 있습니다.


### 참고한 사이트

[Overview | TanStack Query Docs](https://tanstack.com/query/v3/docs/react/overview)

[React react-query, 리액트 쿼리를 사용해야 하는 이유](https://lasbe.tistory.com/163)

[React-Query React-Query 개념잡기](https://velog.io/@kandy1002/React-Query-%ED%91%B9-%EC%B0%8D%EC%96%B4%EB%A8%B9%EA%B8%B0)

[React TanStack Query v4 (React Query)](https://beomy.github.io/tech/react/tanstack-query-v4/#query%EC%99%80-mutation)

[TanStack Query v5 정식 버전 살펴보기 (리액트 쿼리)](https://www.moonkorea.dev/React-TanStack-Query-v5-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0-(%EB%A6%AC%EC%95%A1%ED%8A%B8%EC%BF%BC%EB%A6%AC)#%EC%A3%BC%EC%9A%94-%EB%B3%80%EA%B2%BD-%EC%82%AC%ED%95%AD)