코드를 깃헙에 푸시하면 젠킨스의 파이프라인을 타고 웹서버로 빌드 파일이 전송됩니다. 웹서버에선 그 파일로 컨테이너가 생성되며, blue-green  방식을 통해 무중단 배포가 이뤄지고, 사용자는 nginx에 의해 앱 서버로 연결됩니다. 클라우드 플랫폼은 Naver Cloud Platform을 사용했습니다.

<img width="1738" alt="스크린샷 2023-02-15 오후 3 15 32" src="https://user-images.githubusercontent.com/66104031/218947675-67efaf89-ce30-48b1-9e99-5f1d75c71d29.png">
