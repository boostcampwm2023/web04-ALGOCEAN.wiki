## 문서에디터에서 사진을 업로드하기 위해 사용자가 사진을 올리면 <br/> Naver Cloud Platform 으로 사진을 보내서 url을 돌려받으면 된다.

1. Naver Cloud Platform CORS 설정

   Naver Cloud Platform의 버켓에 CORS 설정을 하려면 놀랍게도 NCP 콘솔에서 이루어지지 않는다.

   cli나 외부 client tool을 사용해야한다.

   [Object Storage Bucket에 CORS 설정하기](https://docs.3rdeyesys.com/storage/ncloud-storage-object-storage-bucket-cors-setting-guide.html#s3-browser-%EC%82%AC%EC%9A%A9)

   [S3 Browser - Amazon S3 Client for Windows. User Interface for Amazon S3. S3 Bucket Explorer.](https://s3browser.com/)

   ![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/f0404565-cfe1-432d-b000-bbef491dbd26)

   이런식으로 계정을 만들면 아래와 같은 화면이 뜬다.

   ![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/f0404565-cfe1-432d-b000-bbef491dbd26)

   ![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/13625189-b86c-407b-892d-21986a5fc8a8)

   ![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/6bd48037-19b7-4118-8f8a-bfc11d0d7c67)

   위의 과정들을 거쳐서 버킷에 CORS를 허용해 줄 수 있다.

2. ncp로 파일 업로드

```jsx
const { VITE_BASE_URL, VITE_AWS_ACCESS_KEY_ID, VITE_AWS_SECRET_ACCESS_KEY } =
  import.meta.env;

export const S3 = new AWS.S3({
  endpoint: endpoint,
  region: region,
  credentials: {
    accessKeyId: VITE_AWS_ACCESS_KEY_ID,
    secretAccessKey: VITE_AWS_SECRET_ACCESS_KEY,
  },
});
```

먼저 위와 같이 S3 객체를 만든다. 
이때 ACCESS_KEY_ID와 SECRET_ACCESKK_KEY는 .env에서 가져온다.

```jsx
// 이미지 업로드
  const uploadCallback = async (file: FileProps) => {
    const folder_name = 'question/';
    const object_name = file.name;
    const bucket = 'algocean';

    // 파일 업로드
    await S3.putObject({
      Bucket: bucket,
      Key: folder_name + object_name,
      ACL: 'public-read',
      // ACL을 지우면 전체 공개되지 않습니다.
      Body: file,
    }).promise();
  };
```

위와 같은 코드로 NCP에 파일을 업로드 할 수 있다.

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/4a3362b9-83b5-4570-abe9-93e8be6a4b42)

3. 파일 디렉토리 처리

한 폴더에 모든 이미지를 넣는 건 파일을 관리하는 입장에서 다루기 힘들다.

따라서 년, 월, 일 별로 디렉토리를 만들어주었다.

```jsx
// 이미지 업로드
  const uploadCallback = async (file: FileProps) => {
    const object_name = file.name;
    const bucket = 'algocean';

    // 이미지를 업로드할 년 월 일 폴더 생성
    const currentDate = new Date();
    const year = currentDate.getFullYear();
    const month = (currentDate.getMonth() + 1).toString().padStart(2, '0');
    const day = currentDate.getDate().toString().padStart(2, '0');
    const folder_path = `images/${year}/${month}/${day}/`;

    // 파일 업로드
    await S3.putObject({
      Bucket: bucket,
      Key: folder_path + object_name,
      ACL: 'public-read',
      // ACL을 지우면 전체 공개되지 않습니다.
      Body: file,
    }).promise();
  };
```

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/bb58f2c1-2e78-4a74-b644-a7f9605987da)

4. 파일 명 중복 처리

위의 방식대로 진행하더라도 결국 같은 날에 업로드된 같은 이름의 이미지는 뒤에 이미지로 덮어 씌워지게 되어있다. 따라서 uuid를 통해 고유의 url을 가질 수 있도록 해주자.

```jsx
// 이미지 업로드
  const uploadCallback = async (file: FileProps) => {
    const bucket = 'algocean';

    // 이미지를 업로드할 년 월 일 폴더 생성
    const currentDate = new Date();
    const year = currentDate.getFullYear();
    const month = (currentDate.getMonth() + 1).toString().padStart(2, '0');
    const day = currentDate.getDate().toString().padStart(2, '0');
    const folder_path = `images/${year}/${month}/${day}/`;

    const object_name = uuidv4().toString().replace(/-/g, '') + file.name;

    // 파일 업로드
    await S3.putObject({
      Bucket: bucket,
      Key: folder_path + object_name,
      ACL: 'public-read',
      // ACL을 지우면 전체 공개되지 않습니다.
      Body: file,
    }).promise();
  };
```

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/848c68fe-f005-4643-9848-05daca06a184)