react 컨테이너 이미지 만들기

```docker
FROM nginx:1.25
COPY . /usr/share/nginx/html
```

ssgyu/algocean-react:latest 로 docker hub에 업로드 했음.

helm chart 작성

[2. Helm chart 생성, 테스트, 패키징, Helm Repository에 배포하기](https://happycloud-lee.tistory.com/5)

[Kuberentes로 React앱 배포하기(5단계)](https://metleeha.tistory.com/entry/Kuberentes%EB%A1%9C-React%EC%95%B1-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B05%EB%8B%A8%EA%B3%84)

[[Deploy a Full-Stack Go and React App on Kubernetes](https://betterprogramming.pub/deploy-a-full-stack-go-and-react-app-on-kubernetes-4f31cdd9a48b)](https://betterprogramming.pub/deploy-a-full-stack-go-and-react-app-on-kubernetes-4f31cdd9a48b)

[kubernetes Helm으로 nginx ingress controller 설치하기](https://hyeo-noo.tistory.com/385)

[2. Helm chart 생성, 테스트, 패키징, Helm Repository에 배포하기](https://happycloud-lee.tistory.com/5)

[ALB Ingress Controller 설정](https://guide.ncloud-docs.com/docs/k8s-k8suse-albingress)

[Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

[NKS Ingress 생성](https://code1212-uh.tistory.com/56)

## HELM 차트 작성

2023.12.06 배포 일부 성공

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/80a7a595-7967-4dc5-a604-41b9d95244e0)
[ALGOCEAN](http://ing-default-algoceanreac-b8a1d-21014841-12d1e35937d9.kr.lb.naverncp.com/)

horizontal pod auto scaling HPA 적용

## hpa unknown 문제 발생

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/14d7d220-dd1e-4bfa-aba7-2a92bb571503)

[How to fix failed get resource metric in Kubernetes HPA - Aptakube Blog](https://aptakube.com/blog/how-to-fix-failedgeteesourcemetric-hpa)

resource 정의해서 해결

![image](https://github.com/boostcampwm2023/web04-ALGOCEAN/assets/87417773/c77ca97b-eee9-4b5a-a826-375f89342d8c)
## Nest.js HELM 차트도 따로 만들어서 배포 완료

## ALB는 rewrite가 안되서 nginx ingress controller로 변경

되는 줄 알고 한참 헤맸음

## Let’s encryt 적용

[Securing NGINX-ingress](https://cert-manager.io/docs/tutorials/acme/nginx-ingress/)

## 마지막으로 환경변수 설정만 하면 배포 완료

jenkins 에서 k8s 배포용 이미지를 추가적으로 빌드하도록 하겠음.

prod용 이미지를 빌드하려하는데 일단 swagger 때문에 오류안나나 확인 필요

- 로컬 환경에서 node_modules 삭제 후