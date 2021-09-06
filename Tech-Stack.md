![기술스택](https://user-images.githubusercontent.com/64529208/132216663-6d6670e0-f14f-4562-806c-48071656e92a.png)

------

#### JAVA / SpringBoot / Spring Data JPA / Spring Security /Query Dsl / MySQL / Gradle / redis / S3

- JWT 토큰(AccessToken, RefreshToken) 기반 인증방식 사용
- AccessToken을 통해 권한 인증, RefreshToken을 통해 만료된 AccessToken을 재발급
- RefreshToken은 Redis를 통해 일정 기간동안만 유효하도록 설정
- 사용하지 않는 AccessToken은 Redis의 BlackList를 통해 구별

#### React.js / Recoil / styled-component / axios / openvidu-library-react

- 특이사항 없음

#### Jenkins

- release branch에 대한 Push Event시 자동 Test / Build 진행(CI)
- release branch push시 원격 서버의 배포 스크립트 실행(CD)

#### Kubernetes

- 특이사항 없음

#### NGiNX

- 특이사항 없음

#### openVidu

- 특이사항 없음