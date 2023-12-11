## User API에서 400 error가 발생하는 버그 수정

### 발견 과정

- /users/me로 GET 요청을 보냈는데 User not found가 응답으로 돌아옴

### 400 error
![image (3)](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/70432496/c9b030e2-9fcc-4e16-b0d4-039378657624)


### 원인

- user.UserId를 참조해야하지만 user.id를 참조함
![image (4)](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/70432496/1d4de718-568a-4ea3-9432-076ca6e019dd)


- user.provider의 값이 undefined임
![image (5)](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/70432496/b4468a99-fd13-4ad4-a9c4-638cf20b6841)
![image (6)](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/70432496/48c9349d-be8d-4139-91fa-724372229415)


### 해결

- user id를 참조할 수 있도록 user.UserId로 수정
    
![Untitled (1)](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/70432496/b7ab6e04-2855-4bbf-8dad-f13a59427804)

    
- req.user.provider 값을 이용할 수 있도록 jwt strategy 수정
![Untitled (2)](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/70432496/e7ff34e5-9e70-4ce7-af2d-b412863d4e08)

