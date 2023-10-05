# Memcached 말고 Redis
세션 정보(토큰)와 담배 정보 등 자주 쓰이는 정보를 캐시했습니다. 캐시 저장소로 Redis와 Memcached 중에 고민했었는데, Memcached가 쓰기 성능은 좋지만, 캐시 특성상 읽기 기능이 훨씬 많이 쓰이기 때문에, 읽기 성능이 좋으면서 다양한 자료구조와 evict 정책, 트랜잭션 등 스프링에서 관리와 운영이 편리한 많은 기능들을 제공하는 Redis를 선택했습니다.

# Hash 자료구조를 이용해 탐색시간 줄이기
담배 검수를 진행하면, 담배 목록의 200개 항목 중 1개씩 수정이 계속 이뤄지는데, 이 각각의 항목들을 각각 cache key를 가진 채 캐시에 올리기엔 한 명의 사용자로 인해 너무 많은 cache entry가 생기고, 탐색 시간도 길어질 것이라고 생각했습니다. 그렇다고 담배 목록 전체를 1개의 entry로 캐시에 올리기엔 수정이 필요한 양(1개)과, 실제 조회/갱신되어야 하는 양(200개)이 너무 차이가 나는 문제가 있었습니다. 그래서 , Redis의 Hash(Map) 자료구조를 이용해, 딱 필요한 항목만 O(1) 시간 복잡도로 조회하고 갱신할 수 있게 했습니다.

[🔗 캐시 모듈로 간편하게 캐시와 DB 연계 활용](https://github.com/leehyeonmin34/dambae200/wiki/%EC%BA%90%EC%8B%9C-%EB%AA%A8%EB%93%88%EB%A1%9C-%EA%B0%84%ED%8E%B8%ED%95%98%EA%B2%8C-%EC%BA%90%EC%8B%9C%EC%99%80-DB-%EC%97%B0%EA%B3%84-%ED%99%9C%EC%9A%A9)

<img width="1004" alt="스크린샷 2023-06-25 오후 3 44 40" src="https://github.com/leehyeonmin34/dambae200/assets/66104031/ef6b2ee2-02cd-4013-bf8f-dd0b9fc7e6c1">


