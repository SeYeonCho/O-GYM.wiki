✅ recoilize라는 라이브러리 내부 코드 오류 사항 발견 (21.7.21)

---

- 라이브러리 내부 코드를 까서 수정했지만, 입력이 많아지는 경우 tool이 죽어버리는 문제가 발생
- 일단 이 라이브러리는 해제한다
  - 그러면 recoil 시각화나 디버깅은 무슨 수로 하지
  - https://github.com/open-source-labs/Recoilize/issues/136 - 관련 오류 해결 링크
- 다른 라이브러리들은 인식자체를 못함 => reactime, atomos 등
  - https://dev.to/coleredfearn/atomos-a-new-recoil-visualization-tool-powered-by-react-flow-4b6l





✅ Entity의 생성자로 @Builder 사용 시 , 상속관계에서 문제 발생(21.7.21)

---

- @Builder 대신 @SuperBuilder 어노테이션을 부모클래스와 자식클래스의 머리위에 선언함으로써 자식 클래스에서 build() 를 통해 부모클래스 필드를 생성자에서 자유롭게 사용가능하도록 할 수 있다.



✅ 1:N 단방향 연관관계 매핑 (21.7.22)

---

- 1:N 단방향 연관관계 매핑 시 JoinColumn(name=”xxx”)에서 xxx부분에 자신의 pk 컬럼명이 들어와야한다. 그리고, 그 전에 1:N 연관관계에서의 단방향은 될 수 있으면 사용하지 않는 것이 좋다고 한다. 대신 반대편에 @JoinColumn(insertable=false, updatable=false) annotation을 통해 읽기 전용 필드를 사용해서 양방향처럼 사용하는 방법을 사용하도록 하자.



✅ CRI-O 설치시 버전 문제 (21.7.22)

---

- 미리 설정된 환경 변수가 있어 에러가 발생했다. 설정된 환경변수가 미리 지정되어 있는 것이었어서, 그에 따른 충돌이 발생했었다. 미리 환경 변수를 확인하는 버릇을 들여야겠다.



✅ EC2 가상화 기능 미 지원 (21.7.26)

---

- 가상화 기능이 EC2에서 지원하지 않아서, microk8s로 설치해야만 했습니다.



✅ Cluster Ip를 통해 외부에서 서비스 접근 불가(21.7.27)

---

- clusterIP를 통해 외부에서 서비스를 접근할 수 없어 NodePort 방식으로 jenkins svc 방식을 바꾸어 외부에서도 접근할 수 있게 함 



✅ Jenkins로 받아온 소스를 빌드하는 것에 실패(21.7.27)

---

- 현재 Gradle 빌드가 제대로 되고 있지 않은데, 여러 원인들에 대해서 테스트해보았지만 아직 원인을 찾지 못했다. 
- 2현재로서는 JVM이 문제가 아닐까 추정. 내일 이 부분에 대해 다시 검토해봐야할듯하다.



✅ gradle 실행 안되는 이슈(21.7.28)

---

- 해결 방법  https://stackoverflow.com/questions/17668265/gradlew-permission-denied
- 빌드 시 오류가 발생해서, --no-damon을 추가, --exclude-task test를 추가해서 skip으로 해둔 것이 제일 아쉬움 



✅ Spring Rest Docs 적용 중 Gradle 버전으로 인해 문제 발생(21.7.29)

---

- compile이 deprecated 되었으며, Gradle 최신 버전에서 implemetation이 compile을 대체한다고 공식문서에서 언급되어있다. 2따라서 testcompile -> testimplements로 변경합니다.
- 단위테스트 수행 중 한글로 인한 깨짐 문제가 발생했다. mock 객체 setup시 UTF-8을 세팅해주어야한다.



✅ 백엔드 배포 과정에서 Docker run 중인 서버에 connect refused 발생(21.8.2)

---

- 프론트엔드와 백엔드의 통신과정에서 CORS가 발생
- 스프링부트 프로그램 내에서 server-port 를 지정해주지않아서 발생한 문제였다.



✅ 프론트엔드와 백엔드의 통신과정에서 CORS가 발생(21.8.3)

---

- 사용할 수 있는 대부분의 방법을 시도했으나 실패하여서, reverse proxy를 시도하였다. 
- 2결과적으로 성공했으나, 왜 백엔드에서 헤더가 넘어가지 않는지는 미지수이다.



✅ secret를 ingress에 붙일 때 네임스페이스 설정을 default에 해주어야 함 (21.8.9)

---

- 왜 인지는 모르겠지만, 다른 네임스페이스(ex) ingress)에 하면 인식 못하는 문제가 발생 



✅ 현재는 모니터링, 그래픽 툴을 nodeport로 열어두고 있는데, 다른 방법으로 열 수 있는지 찾아봐야겠다(21.8.11)

---

- https로는 열리지 않는 다는 문제가 존재한다 
- 저희 서비스에서 사용하는 기본 포트 정리를 아래에 추가합니다

```
microk8s kubectl patch svc grafana --type='json' -p '[{"op":"replace","path":"/spec/type","value":"NodePort"}]'
microk8s kubectl patch svc prometheus-k8s --type='json' -p '[{"op":"replace","path":"/spec/type
```



✅ OpenVidu 내부의 Nginx 포트번호와 기존에 사용하던 ingress 포트번호와 충돌이 발생했다. (21.8.11)

---

- 공식문서를 참조하여 Openvidu Nginx를 커스텀하여 해결하였다. https://docs.openvidu.io/en/2.17.0/troubleshooting/#16-how-can-i-customize-deployed-nginx



✅ Redis 저장소 분리에서 Bean 주입쪽에 문제(21.8.12)

---

- Redis 저장소 분리에서 Bean 주입쪽에 문제가 있었다.  RedisTemplate에 각각 네이밍을 주고 작업하려고했는데, 기본 값인 RedisTemplate이 없으면 에러가 발생하는 듯 했다. 하여 하나는 기본으로, 하나는 추가적인 네이밍을 주고 @Qualifer 어노테이션을 통해 직접 주입해주었다.  https://www.youtube.com/watch?v=mPB2CZiAkKM&t=2s

✅ React에서 발생하는 exhastive-deps (21.8.16)

---

- React에서 발생하는 exhastive-deps를 해결하는 중  https://kyounghwan01.github.io/blog/React/exhaustive-deps-warning/

  

✅ API Response로  Pageable을 리턴해주었었는데, 역직렬화 관련 이슈가 있었다.(21.8.17)

---

- API Response로  Pageable을 리턴해주었었는데, 역직렬화 관련 이슈가 있었다. 여러가지 것들을 시도했으나, 근본적으로 Pageable을 도대체 왜 리턴하는 것인가라는 의문에 도달하였고, 검토 끝에 필요하지 않은 리턴 값이라는 결론을 내려 삭제하는 것으로 해결되었다.
- PageImpl 또한 직렬화 관련 이슈가 있어 커스텀하는 것으로 해결하였다.