## 고려할 점

1. 조회수 추이를 파악하기 위해선 단순히 조회수를 증가시키는 것뿐만 아니라 언제 증가시켰는지 알아야함.
    
    이 때문에 조회 로그를 어딘가 저장해야함.
    
    1. DB에 저장 (nest.js service)
    2. 로그파일에 저장 (nginx)
    3. 로그파일(.log 또는 redis)에 저장 후 DB에 주기적으로 벌크 삽입
2. 조회수 급상승 게시물 판단 로직
다양한 방식으로 조회수 급상승 여부를 판단할 수 있다.
    1. 네이버 급상승 검색어 로직 - (현재 검색량 - 예상 검색량)/예상검색량 이 높은 검색어를 급상승 검색어로 보여주는 것으로 보임.
    2. 최근 n분간의 조회수가 가장 높은 게시물
    3. 최근 n분간의 조회수/m~n분 사이 조회수가 높은 게시물
    

## 결정

구현의 편의성이 보장되고 기능의 목적을 충족하는 방식으로 결정 1번 방식 선택
→ 차후 3번방식으로 변경

1. ViewLog Table에 바로 저장 (추후 redis 캐싱 적용해도 좋을듯)
2. 최근 30분 내에 조회수가 가장 높은 게시물 선정

```jsx
async getTrendingQuestions(): Promise<number[]> {
  const thirtyMinutesAgo = new Date();
  thirtyMinutesAgo.setMinutes(thirtyMinutesAgo.getMinutes() - 30);

  const trendingQuestionIds = await this.prisma.viewLog.groupBy({
    by: ['questionId'],
    _count: { views: true },
    where: {
      createdAt: {
        gte: thirtyMinutesAgo,
      },
    },
    orderBy: {
      views: 'desc',
    },
    take: 1,
    select: {
      questionId: true,
    },
  });

  return trendingQuestionIds.map((entry) => entry.questionId);
}
```

## 참고자료

[https://blog.bizspring.co.kr/wp-content/uploads/2013/06/Book_1_웹사이트의_측정과_분석Compact_버전_1.6.pdf](https://blog.bizspring.co.kr/wp-content/uploads/2013/06/Book_1_%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8%EC%9D%98_%EC%B8%A1%EC%A0%95%EA%B3%BC_%EB%B6%84%EC%84%9DCompact_%EB%B2%84%EC%A0%84_1.6.pdf)

[개발일지 230608 실시간 급상승 검색어 알고리즘](https://seungjjun.tistory.com/283)](https://seungjjun.tistory.com/283)

[베스트 게시물 관련 게시판 구현 (내 프로젝트에 적용)](https://dlgkstjq623.tistory.com/391)

[Project Spring Scheduler로 조회수 로직 캐싱 구현하기 (feat. Redis)](https://velog.io/@bagt/Spring-Scheduler%EB%A1%9C-%EC%A1%B0%ED%9A%8C%EC%88%98-%EB%A1%9C%EC%A7%81-%EC%BA%90%EC%8B%B1-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)