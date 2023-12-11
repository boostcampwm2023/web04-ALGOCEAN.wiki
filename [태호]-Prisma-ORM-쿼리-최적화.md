Prisma ORM 쿼리 최적화

Prisma가 생성한 쿼리 로깅 하는 법

```tsx
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }

  // set logging
  constructor() {
    super({
      log: ['query', 'info', 'warn', 'error'],
    });
  }
}
```

```sql
# 쿼리 로깅
# createOneQuestionDraft
SELECT `algocean`.`Question_Temporary`.`Id`, `algocean`.`Question_Temporary`.`UserId`, `algocean`.`Question_Temporary`.`Title`, `algocean`.`Question_Temporary`.`
Content`, `algocean`.`Question_Temporary`.`Tag`, `algocean`.`Question_Temporary`.`ProgrammingLanguage`, `algocean`.`Question_Temporary`.`OriginalLink`, `algocean`.`Question_Temporary`.`CreatedAt`
FROM `algocean`.`Question_Temporary`
WHERE `algocean`.`Question_Temporary`.`UserId` = ? LIMIT ? OFFSET ?

# create question
BEGIN
SELECT `algocean`.`User`.`Id` FROM `algocean`.`User` WHERE (`algocean`.`User`.`Id` = ? AND 1=1)
INSERT INTO `algocean`.`Question` (`Id`,`UserId`,`Title`,`Content`,`Tag`,`ProgrammingLanguage`,`OriginalLink`,`IsAdopted`,`CreatedAt`,`UpdatedAt`,`ViewCount`,`LikeCount`) VALUES (?,?,?,?,?,?,?,?,?,?,?,?)
SELECT `algocean`.`Question`.`Id`, `algocean`.`Question`.`UserId`, `algocean`.`Question`.`Title`, `algocean`.`Question`.`Content`, `algocean`.`Question`.`Tag`, `algocean`.`Question`.`ProgrammingLanguage`, `algocean`.`Question`.`OriginalLink`, `algocean`.`Question`.`IsAdopted`, `algocean`.`Question`.`CreatedAt`, `algocean`.`Question`.`UpdatedAt`, `algocean`.`Question`.`ViewCount`, `algocean`.`Question`.`LikeCount`, `algocean`.`Question`.`DeletedAt` FROM `algocean`.`Question` WHERE `algocean`.`Question`.`Id` = ? LIMIT ? OFFSET ? 
SELECT `algocean`.`User`.`Id` FROM `algocean`.`User` WHERE (`algocean`.`User`.`Id` = ? AND 1=1)
UPDATE `algocean`.`User` SET `Points` = (`algocean`.`User`.`Points` + ?) WHERE (`algocean`.`User`.`Id` IN (?) AND (`algocean`.`User`.`Id` = ? AND 1=1))
SELECT `algocean`.`User`.`Id`, `algocean`.`User`.`UserId`, `algocean`.`User`.`Password`, `algocean`.`User`.`Nickname`, `algocean`.`User`.`ProfileImage`, `algocean`.`User`.`Points`, `algocean`.`User`.`CreatedAt`, `algocean`.`User`.`UpdatedAt`, `algocean`.`User`.`DeletedAt`, `algocean`.`User`.`GithubId` FROM `algocean`.`User` WHERE `algocean`.`User`.`Id` = ? LIMIT ? OFFSET ?
SELECT `algocean`.`User`.`Id` FROM `algocean`.`User` WHERE (`algocean`.`User`.`Id` = ? AND 1=1)
INSERT INTO `algocean`.`Point_History` (`Id`,`UserId`,`PointChange`,`Reason`,`ChangeDate`) VALUES (?,?,?,?,?)
SELECT `algocean`.`Point_History`.`Id`, `algocean`.`Point_History`.`UserId`, `algocean`.`Point_History`.`PointChange`, `algocean`.`Point_History`.`Reason`, `algocean`.`Point_History`.`ChangeDate` FROM `algocean`.`Point_History` WHERE `algocean`.`Point_History`.`Id` = ? LIMIT ? OFFSET ?
SELECT `algocean`.`Question_Temporary`.`Id`, `algocean`.`Question_Temporary`.`UserId`, `algocean`.`Question_Temporary`.`Title`, `algocean`.`Question_Temporary`.`Content`, `algocean`.`Question_Temporary`.`Tag`, `algocean`.`Question_Temporary`.`ProgrammingLanguage`, `algocean`.`Question_Temporary`.`OriginalLink`, `algocean`.`Question_Temporary`.`CreatedAt` FROM `algocean`.`Question_Temporary` WHERE (`algocean`.`Question_Temporary`.`Id` = ? AND 1=1) LIMIT ? OFFSET ?
DELETE FROM `algocean`.`Question_Temporary` WHERE (`algocean`.`Question_Temporary`.`Id` = ? AND 1=1)
COMMIT
```

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/6bb356b0-c52c-4d2c-8612-471d0a156c5e)

[](http://chongmoa.com/sql/8840)

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/b2043fa0-64b6-4f0b-945a-ffed1d111d67)

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/eb283db8-6c9d-421e-8523-ee2ac7659164)

가운데에 TPS 가 안 좋은 부분은 DNS 를 거쳐서 요청을 보냈을 때의 결과.

양 옆은 k8s 클러스터에 요청, ncp server ip에 직접 요청

수행 작업은 nginx 내부의 html 응답 받기.(가벼운 작업)

[[Kubernetes NGINX Ingress Controller의 성능 테스트](https://nginxstore.com/blog/kubernetes/kubernetes-nginx-ingress-controller-%EC%9D%98-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8/)](https://nginxstore.com/blog/kubernetes/kubernetes-nginx-ingress-controller-의-성능-테스트/)

---

Prisma에서 제공하는 기능을 사용하지 않고 raw query를 날림으로써 쿼리 로깅에서 볼 수 있었던 불필요한 쿼리를 제거하기로 함

```tsx
// 수정 전 코드
async createOneQuestion(
    createQuestionDto: CreateQuestionDto,
    userId: number,
  ): Promise<number> {
    try {
      const question = this.prisma.question.create({
        data: {
          User: {
            connect: {
              Id: userId,
            },
          },
          Title: createQuestionDto.title,
          Content: createQuestionDto.content,
          Tag: createQuestionDto.tag,
          ProgrammingLanguage: createQuestionDto.programmingLanguage,
          OriginalLink: createQuestionDto.originalLink,
        },
      });

      const updatePoint = this.prisma.user.update({
        where: {
          Id: userId,
        },
        data: {
          Points: {
            increment: 10,
          },
        },
      });

      const updatePointHistory = this.prisma.point_History.create({
        data: {
          User: {
            connect: {
              Id: userId,
            },
          },
          PointChange: 10,
          Reason: 'create question',
        },
      });

      const deleteDraft = this.prisma.question_Temporary.delete({
        where: {
          Id: createQuestionDto.draftId,
        },
      });

      const queryResult = await this.prisma.$transaction([
        question,
        updatePoint,
        updatePointHistory,
        deleteDraft,
      ]);

      return queryResult[0].Id;
    } catch (error) {
      throw new Error('Failed to create question');
    }
  }
  async readOneQuestion(id: number): Promise<ReadQuestionDto> {
    const readQuestion = this.prisma.question.findUnique({
      where: {
        Id: id,
        DeletedAt: null,
      },
      include: {
        User: {
          select: {
            Nickname: true,
            LikeInfo: {
              where: {
                LikedEntityId: id,
              },
            },
          },
        },
      },
    });

    const updateViewCount = this.prisma.question.update({
      where: {
        Id: id,
      },
      data: {
        ViewCount: {
          increment: 1,
        },
      },
    });

    const queryResult = await this.prisma.$transaction([
      readQuestion,
      updateViewCount,
    ]);

    this.logView(id);

    const question = queryResult[0];

    return {
      id: question.Id,
      title: question.Title,
      nickname: question.User.Nickname,
      content: question.Content,
      tag: question.Tag,
      createdAt: question.CreatedAt,
      programmingLanguage: question.ProgrammingLanguage,
      originalLink: question.OriginalLink,
      isAdopted: question.IsAdopted,
      viewCount: question.ViewCount,
      likeCount: question.LikeCount,
      isLiked: question.User.LikeInfo[0]?.IsLiked || false,
    };
  }

// 수정 후 코드
async createOneQuestion(
    createQuestionDto: CreateQuestionDto,
    userId: number,
  ): Promise<number> {
    try {
      const startTime = process.hrtime();

      // Question 생성
      await this.prisma.$executeRaw`
      INSERT INTO Question (UserId, Title, Content, Tag, ProgrammingLanguage, OriginalLink)
      VALUES (${userId}, ${createQuestionDto.title}, ${createQuestionDto.content}, 
              ${createQuestionDto.tag}, ${createQuestionDto.programmingLanguage}, ${createQuestionDto.originalLink});
    `;

      // User의 Points 업데이트
      await this.prisma.$executeRaw`
      UPDATE User
      SET Points = Points + 10
      WHERE Id = ${userId};
    `;

      // Point_History에 기록 추가
      await this.prisma.$executeRaw`
      INSERT INTO Point_History (UserId, PointChange, Reason)
      VALUES (${userId}, 10, 'create question');
    `;

      // Question_Temporary 삭제
      await this.prisma.$executeRaw`
      DELETE FROM Question_Temporary
      WHERE Id = ${createQuestionDto.draftId};
    `;

      // 마지막으로 생성된 Question의 ID 반환
      const question = await this.prisma
        .$queryRaw`SELECT Id FROM Question WHERE UserId = ${userId} ORDER BY CreatedAt DESC LIMIT 1;`;
      
      const endTime = process.hrtime(startTime);
      console.log(`Execution time: ${endTime[0]}s ${endTime[1] / 1000000}ms`);

      return question[0].Id;
    } catch (error) {
      throw new Error('Failed to create question');
    } finally {
      await this.prisma.$disconnect();
    }
  }
```

수행 결과

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/d2aa13e9-9921-4817-85f8-6af75138d635)

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/afb33e99-09f0-4f4f-b8ed-a40cbb740fcc)

71.9582ms → 63.3015ms

약 12% 성능 향상을 보임