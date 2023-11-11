> ### 요약이 있어요!
> 각 글 상단에 '요약'을 읽으시면 빠르게 훑으실 수 있어요.
> <br/>
> 🔥 표시는 더 강조하고 싶은 내용입니다.

<br />


# 문제 해결 사례

<br />
  
## 운영
[🔗 세션정보를 DB에 중앙화해 저장함으로써 서버를 Stateless하게 유지](https://github.com/leehyeonmin34/dambae200/wiki/%EC%84%9C%EB%B2%84-Scale-out%EC%97%90-%EB%8C%80%EB%B9%84%ED%95%9C-%EC%84%B8%EC%85%98-%EA%B4%80%EB%A6%AC-(DB-%EC%B0%B8%EC%A1%B0-%EB%B0%A9%EC%8B%9D))

[🔗 Jenkins와 Docker, nginx를 이용한 Blue-Green 무중단 배포 🔥](https://github.com/leehyeonmin34/dambae200/wiki/Jenkins%EC%99%80-Docker,-nginx%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%9E%90%EB%8F%99-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC)

[🔗 로드밸런서 적용하면서 CORS, hop-by-hop 헤더, 정적리소스 반환 문제 해결](https://github.com/leehyeonmin34/dambae200/wiki/nginx-%EC%A0%81%EC%9A%A9%ED%95%98%EB%A9%B4%EC%84%9C-CORS,-hop-by-hop-%ED%97%A4%EB%8D%94,-%EC%A0%95%EC%A0%81%EB%A6%AC%EC%86%8C%EC%8A%A4-%EB%B0%98%ED%99%98-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)

[🔗 DB 레플리케이션으로 병목 완화](https://github.com/leehyeonmin34/dambae200/wiki/DB-%EB%A0%88%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98%EC%9C%BC%EB%A1%9C-%EB%B3%91%EB%AA%A9-%EC%99%84%ED%99%94)

[🔗 성능테스트를 통한 서버 튜닝으로 핵심 요청 TPS 239 -> 4292 (스케일업 아웃, 커넥션풀, 스레드풀, 레플리케이션) 🔥](https://github.com/leehyeonmin34/dambae200/wiki/%EC%84%B1%EB%8A%A5%ED%85%8C%EC%8A%A4%ED%8A%B8%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%9C%EB%B2%84-%ED%8A%9C%EB%8B%9D-(%EC%8A%A4%EC%BC%80%EC%9D%BC%EC%97%85-%EC%95%84%EC%9B%83,-%EC%BB%A4%EB%84%A5%EC%85%98%ED%92%80,-%EC%8A%A4%EB%A0%88%EB%93%9C%ED%92%80,-%EB%A0%88%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98))

<br />
  

## 캐시 & Redis

[🔗 Redis hash 자료구조를 이용해 탐색시간 줄이기](https://github.com/leehyeonmin34/dambae200/wiki/Redis-hash-%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-%ED%83%90%EC%83%89%EC%8B%9C%EA%B0%84-%EC%A4%84%EC%9D%B4%EA%B8%B0)

[🔗 간편하게 캐시와 DB를 연계 활용하는 모듈 제작 🔥](https://github.com/leehyeonmin34/dambae200/wiki/%EC%BA%90%EC%8B%9C-%EB%AA%A8%EB%93%88%EB%A1%9C-%EA%B0%84%ED%8E%B8%ED%95%98%EA%B2%8C-%EC%BA%90%EC%8B%9C%EC%99%80-DB-%EC%97%B0%EA%B3%84-%ED%99%9C%EC%9A%A9)

[🔗 원자성을 위해 Redis에 @Transactional 적용하기](https://github.com/leehyeonmin34/dambae200/wiki/%EC%9B%90%EC%9E%90%EC%84%B1%EC%9D%84-%EC%9C%84%ED%95%B4-Redis%EC%97%90-@Transactional-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)

[🔗 쓰기스큐 방지를 위해 분산락 AOP 제작](https://github.com/leehyeonmin34/dambae200/wiki/%EC%93%B0%EA%B8%B0%EC%8A%A4%ED%81%90-%EB%B0%A9%EC%A7%80%EB%A5%BC-%EC%9C%84%ED%95%B4-%EB%B6%84%EC%82%B0%EB%9D%BD-AOP-%EC%A0%81%EC%9A%A9)

[🔗 Redis Pipeline으로 Bulk Insert 시 네트워크 병목 개선](https://github.com/leehyeonmin34/dambae200/wiki/Redis-Pipeline%EC%9C%BC%EB%A1%9C-Bulk-Insert-%EC%8B%9C-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%B3%91%EB%AA%A9-%EA%B0%9C%EC%84%A0)

[🔗 캐시에 저장-로드할 때 리플렉션으로 DTO-Entity 변환](https://github.com/leehyeonmin34/dambae200/wiki/%EC%BA%90%EC%8B%9C%EC%97%90-%EC%A0%80%EC%9E%A5-%EB%A1%9C%EB%93%9C%ED%95%A0-%EB%95%8C-%EB%A6%AC%ED%94%8C%EB%A0%89%EC%85%98%EC%9C%BC%EB%A1%9C-DTO%E2%80%90Entity-%EB%B3%80%ED%99%98)

[🔗 캐시와 세션별로 Redis 서버 분리 및 eviction, maxmeory 최적화](https://github.com/leehyeonmin34/dambae200/wiki/%EC%BA%90%EC%8B%9C%EC%99%80-%EC%84%B8%EC%85%98%EB%B3%84%EB%A1%9C-Redis-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC-%EB%B0%8F-eviction,-maxmeory-%EC%B5%9C%EC%A0%81%ED%99%94)

[🔗 코드 수준의 동적 스케줄러로 캐시에서 DB로 Write-Back](https://github.com/leehyeonmin34/dambae200/wiki/%EB%8F%99%EC%A0%81-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%BA%90%EC%8B%9C-Write-back%EC%9C%BC%EB%A1%9C-DB-%ED%86%B5%EC%8B%A0-%ED%9A%9F%EC%88%98-%EC%A4%84%EC%9D%B4%EA%B8%B0)


<br />
  

## DB
[🔗 DB 병목 지양을 위한 N + 1 쿼리 지양](https://github.com/leehyeonmin34/dambae200/wiki/JPA%EC%9D%98-%ED%8A%B9%EC%84%B1%EC%9D%84-%EC%9D%B4%ED%95%B4%ED%95%9C-%EC%B5%9C%EC%A0%81%ED%99%94)

[🔗 DB 락 최소화를 위한 @Transational 최소화](https://github.com/leehyeonmin34/dambae200/wiki/DB-%EB%9D%BD-%EC%B5%9C%EC%86%8C%ED%99%94%EB%A5%BC-%EC%9C%84%ED%95%9C-@Transactional-%EC%B5%9C%EC%86%8C%ED%99%94)


<br />

## 소켓 통신

[🔗 잦은 수정의 공동 편집을 이벤트 기반의 STOMP 소켓통신으로 구현](https://github.com/leehyeonmin34/dambae200/wiki/%EC%9E%A6%EC%9D%80-%EC%88%98%EC%A0%95%EC%9D%98-%EA%B3%B5%EB%8F%99-%ED%8E%B8%EC%A7%91%EC%9D%84-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98%EC%9D%98-STOMP-%EC%86%8C%EC%BC%93%ED%86%B5%EC%8B%A0%EC%9C%BC%EB%A1%9C-%EA%B5%AC%ED%98%84)

[🔗 통신 방식에 종속되지 않는 서비스 코드](https://github.com/leehyeonmin34/dambae200/wiki/%ED%86%B5%EC%8B%A0-%EB%B0%A9%EC%8B%9D%EC%97%90-%EC%A2%85%EC%86%8D%EB%90%98%EC%A7%80-%EC%95%8A%EB%8A%94-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%BD%94%EB%93%9C)

[🔗 비지니스 예외 발생 시 소켓 연결 유지하며 예외 메시지 발송](https://github.com/leehyeonmin34/dambae200/wiki/%EB%B9%84%EC%A7%80%EB%8B%88%EC%8A%A4-%EC%98%88%EC%99%B8-%EB%B0%9C%EC%83%9D-%EC%8B%9C-%EC%86%8C%EC%BC%93-%EC%97%B0%EA%B2%B0-%EC%9C%A0%EC%A7%80%ED%95%98%EB%A9%B0-%EC%98%88%EC%99%B8-%EB%A9%94%EC%8B%9C%EC%A7%80-%EB%B0%9C%EC%86%A1)

[🔗 Wrapper 구조를 이용해 HTTP, 소켓 통신에서의 예외를 일관되게 처리](https://github.com/leehyeonmin34/dambae200/wiki/Wrapper-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-HTTP,-%EC%86%8C%EC%BC%93-%ED%86%B5%EC%8B%A0%EC%97%90%EC%84%9C%EC%9D%98-%EC%98%88%EC%99%B8%EB%A5%BC-%EC%9D%BC%EA%B4%80%EB%90%98%EA%B2%8C-%EC%B2%98%EB%A6%AC)

[🔗 Channel Interceptor를 활용한 권한 체크 및 예외 처리](https://github.com/leehyeonmin34/dambae200/wiki/%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-%EA%B6%8C%ED%95%9C-%EA%B2%80%EC%82%AC%EC%99%80-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC)    
- ChannelInterceptor로 소켓 통신 권한 검사
- StompSubProtocolErrorHandler로 ControllerAdvice 밖 예외 처리


  




<br />
  

## 로직이 잘 보이고 유지보수하기 좋은 코드
[🔗 예외 처리 및 일관된 응답 형태](https://github.com/leehyeonmin34/dambae200/wiki/%ED%8A%B8%EB%A6%AC%EA%B5%AC%EC%A1%B0%EC%9D%98-%EB%9F%B0%ED%83%80%EC%9E%84-%EC%98%88%EC%99%B8%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC)
- 트리구조의 런타임 예외 상속 적극 활용
- ControllerAdvice, ExceptionHandler 활용
- 성공, 실패 모두 일정한 HTTP 응답 형태

[🔗 기타](https://github.com/leehyeonmin34/dambae200/wiki/%EB%A1%9C%EC%A7%81%EC%9D%B4-%EC%9E%98-%EB%B3%B4%EC%9D%B4%EA%B3%A0-%EC%9C%A0%EC%A7%80%EB%B3%B4%EC%88%98%ED%95%98%EA%B8%B0-%EC%A2%8B%EC%9D%80-%EC%BD%94%EB%93%9C)