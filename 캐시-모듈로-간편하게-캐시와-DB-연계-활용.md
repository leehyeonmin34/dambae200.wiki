캐시는 DB와 함께 사용되어 다양한 전략으로 활용될 수 있습니다. Look-aside, Write-through, flush(캐시를 DB에 적용) 등 캐시 관련 로직은 모듈로 만들어 앱 전반에서 쓰일 수 있게 했습니다. @Cacheable 방식은 AOP의 Self-Invocation 문제가 있고, 해당 로직이 숨겨지게 되어 동료 개발자로 하여금 실수를 유발할 수 있을 것이라 생각되어 사용하지 않고, RedisTemplate과 CacheManager를 이용해서 구현했습니다. 

만약 캐시 기술이 변경되더라도, 서비스 로직은 변경없고 캐시 모듈 구현부분만 달라지면 되게끔, 캐시 이름 문자열과 key 등 기술 종속적이지 않은 파라미터를 받아 구현되었습니다. DB 관련 로직은 함수를 인자로 받아, 캐시 메서드를 유연한 방식으로 사용할 수 있게 했습니다.

<br />

[🔗 캐시 모듈](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/service/CacheModule.java)
```java
// 복수개의 Key들을 입력받아 조회
    public <K, V> List<V> getAllCacheOrLoadByKeys(String cacheName
            , List<K> keys
            , Function<List<K>
            , List<V>> dbLoadFunction){
        Cache cache = getCache(cacheName);

        List<K> notCachedKeys = new ArrayList<>();
        List<V> result = new ArrayList<>();

        keys.forEach(key -> {
            Cache.ValueWrapper cached = cache.get(key);
            // 캐시에 값 있으면 결과에 추가, 없으면 따로 리스트에 적재
            if (cached != null) result.add((V) cached.get());
            else notCachedKeys.add(key);
        });

        // 캐시되지 않은 값들은 DB에서 불러옴
        List<V> loaded = dbLoadFunction.apply(notCachedKeys);
        result.addAll(loaded);

        return result;
    }
```
<br />

그리고 Entity의 Primary Key를 이용한 Look-aside 조회, write-through 삭제 등 단순하면서 여러 도메인에 걸쳐서 사용될 수 있는 공통 로직은 한 번 더 CacheableRepository라는 클래스 안에 넣고, 특정 도메인의 정보를 인자로 받아 빈으로 등록해서 해당 도메인의 서비스 레이어에서 더 간결하게 호출할 수 있게도 했습니다. 
<br />

[🔗 도메인 공통 인자를 받아 도메인 특화 캐시 모듈 Bean(CacheableRepository) 생성](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/service/CacheableRepository.java)
```java
@RequiredArgsConstructor
public class CacheableRepository<K, V, REPO extends JpaRepository<V, K>> {

    // 도메인 공통 인자들
    final private String cacheName;
    final private REPO repository;
    final private Function<V, K> keyExtractor;
    final private CacheModule cacheModule;

    // 모든 도메인에 쓰일 수 있을만한 공통 로직
    public List<V> getAllCacheOrLoadByKeys(List<K> keys){
        return cacheModule.getAllCacheOrLoadByKeys(cacheName, keys, repository::findAllById);
    }

    ...
```

<br />

[🔗 속성 설정하며 Bean으로 등록](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/config/CacheableRepositoryBeans.java)
```java
@Bean
    public CacheableRepository<Long, Cigarette, CigaretteRepository> cigaretteCacheableRepository(){
        return new CacheableRepository<>(CacheEnv.CIGARETTE, cigaretteRepository, Cigarette::getId, cacheModule);
    }
```
<br />

사용 시 훨씬 적어진 파라미터 (기존 4-5개 -> 1-2개)
```java
Cigarette cigarette = cigaretteCacheableRepository.getCacheOrLoad(request.getCigaretteId());
```

<img width="1029" alt="스크린샷 2023-02-15 오후 12 26 31" src="https://user-images.githubusercontent.com/66104031/218919693-75a3347a-6a4d-4b53-a735-498968c0bd92.png">

필요에 따라 유연함과 간결함을 선택할 수 있는 구조입니다.
