# 기타 문제 해결 사례  

[🔗 DB 병목 지양을 위한 N + 1 쿼리 지양](https://github.com/leehyeonmin34/dambae200/wiki/JPA%EC%9D%98-%ED%8A%B9%EC%84%B1%EC%9D%84-%EC%9D%B4%ED%95%B4%ED%95%9C-%EC%B5%9C%EC%A0%81%ED%99%94)

[🔗 DB 락 최소화를 위한 @Transational 최소화](https://github.com/leehyeonmin34/dambae200/wiki/DB-%EB%9D%BD-%EC%B5%9C%EC%86%8C%ED%99%94%EB%A5%BC-%EC%9C%84%ED%95%9C-@Transactional-%EC%B5%9C%EC%86%8C%ED%99%94)

[🔗 기타](https://github.com/leehyeonmin34/dambae200/wiki/%EB%A1%9C%EC%A7%81%EC%9D%B4-%EC%9E%98-%EB%B3%B4%EC%9D%B4%EA%B3%A0-%EC%9C%A0%EC%A7%80%EB%B3%B4%EC%88%98%ED%95%98%EA%B8%B0-%EC%A2%8B%EC%9D%80-%EC%BD%94%EB%93%9C)

- 알림 조회를 페이징방식으로 했는데, 오프셋기반 페이징은 데이터 삭제, 추가될 때 조회가 누락되거나 중복될 수 있어서 커서 기반 페이징으로 변경