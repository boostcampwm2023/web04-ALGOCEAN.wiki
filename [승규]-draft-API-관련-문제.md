![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/7cfca1f1-a17c-441e-8443-e76cc078788d)
draft는 한 명당 하나씩 만들 수 있게 구현했지만 Jmeter로 요청을 빠르게 하자 1사용자에게 여러 초안이 생겼다. (예상 밖)

이 상태에서 직접 POST /questions/drafts API 를 호출하자 가장 생성된지 오래된 1167번을 반환했기 때문에 큰 문제는 아니라고 볼 수도 있다.

원인은 파악해야될 듯 하다.

prisma가 생성한 쿼리를 들여다보려했는데 그 이전에 문제를 발견했다.

SELECT 문과 CREATE 문을 트랜잭션으로 묶지 않은 코드가 있어서였다. @Tae Ho Kim 

```jsx
async createOneQuestionDraft(userId: number): Promise<number> {
    try {
      const existingDraft = await this.prisma.question_Temporary.findFirst({
        where: {
          UserId: userId,
        },
      });

      if (existingDraft) {
        return existingDraft.Id;
      }

      const draft = await this.prisma.question_Temporary.create({
        data: {
          User: {
            connect: {
              Id: userId,
            },
          },
        },
      });
      return draft.Id;
    } catch (error) {
      throw new Error('Failed to create question draft');
    }
  }
```

이는 Jmeter로 1초에 100명의 사용자가 2개 API를 순서대로 호출했을 때 기준이다. 현재는 유저1에 대해 모든 로직이 수행되지만 다양한 유저가 요청을 보냈다면 좀 더 나은 결과가 나왔을 가능성도 있다. 

POST /questions/drafts API는 가용성이 99% 수준으로 매우 높았다.

하지만 transaction으로 묶여있는 POST /questions API의 가용성은 4%에 불과했다.