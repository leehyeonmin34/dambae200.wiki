
이 서비스는 동시 편집 기능을 지원합니다. 주된 플로우가 약 200개 항목의 담배 목록에서 각 담배의 재고를 입력하거나 순서를 재조정하는 것인데, 이 앱에서는 그러한 편집이 1-2초에 한 번씩 일어납니다. 동시 편집 기능을 구현하기 위해, HTTP 통신의 polling이나 long-polling으로 구현하기엔 실시간성이 부족해지고 잦은 HTTP 통신으로 인해 서버 리소스가 많이 소모되는 문제가 있었습니다.

RPC, 웹스트림도 고려했지만 Stomp 라이브러리를 활용한 웹소켓 통신이 현재 서비스 규모를 고려했을때 적정하고 간단해서 Stomp를 사용했습니다. 같은 담배 목록 페이지에 들어와 있으면 같은 채널을 구독하고 새로운 이벤트에 반응하도록 구현했습니다.

## 관련 코드
[📁 소켓 디렉토리](https://github.com/leehyeonmin34/dambae200/tree/main/src/main/java/com/dambae200/dambae200/global/socket)
<br />
[🔗 소켓 활용 컨트롤러](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/domain/cigaretteOnList/controller/CigaretteOnListStompController.java)

<img width="390" alt="스크린샷 2023-02-11 오후 5 25 05" src="https://user-images.githubusercontent.com/66104031/218248335-62409a04-fd36-429b-8b64-66228aa4bb30.png">
