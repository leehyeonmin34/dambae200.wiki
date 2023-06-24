> ### 요약
> Redis 서버 병목이 걱정되어 세션과 일반캐시 전용으로 서버를 분리해 2개의 레디스를 운용합니다. Redis 설정클래스를 각각 만들었으며 RedisTemplate도 2개를 만들었습니다. 캐시모듈에선 캐시타입(이름)을 기반으로 적절한 RedisTemplate을 사용하도록 했습니다. 그리고 redis 서버들은 maxmemory와 eviction 설정으로 성능을 향상시켰습니다.

# 문제
이 서비스는 대부분의 API요청에 대해 세션키를 검증합니다. 세션정보는 Redis와 DB 모두에 저장되어있지만 보통은 매 번 Redis 서버를 조회하게 됩니다. 레디스는 싱글 스레드기 때문에, 실행중인 명령어 말고는 대기해야합니다. 그래서 많은 커넥션으로부터 요청이 온다면 병목현상이 심해질 것입니다. 또한, 최대 메모리 용량을 설정해두지 않는다면, 레디스의 저장내용이 최대 물리 용량을 초과하면 디스크 내의 스왑영역을 사용함으로써 계속 데이터를 저장하려고하는데, 이는 디스크를 계속 조회하게 되어 레디스의 성능이 저하되는 문제가 있습니다.``

# 서버를 분리하다
그래서 세션 정보를 담는 서버와 일반 캐시를 저장할 서버를 분리해서 운용했습니다. 레디스 서버가 2개면 캐시를 처리할 CPU가 2개가 되므로 성능이 향상됩니다.

<img width="849" alt="스크린샷 2023-06-23 오후 12 30 13" src="https://github.com/leehyeonmin34/dambae200/assets/66104031/d0b72fb7-64a0-4b15-a785-997c4288f71a">



# 스프링 레디스 설정

## 각각 호스트와 포트 등록
application.properties
```yaml
spring:
  redis:
    session:
      host: 49.50.164.244
      port: 6380
    cache:
      host: 49.50.164.244
      port: 6379
```

## 각각 RedisConfig
[Session전용 RedisConfig](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/config/RedisSessionConfig.java) 와 [Cache전용 RedisConfig](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/config/RedisCacheConfig.java) 를 구분해 설정클래스를 만들어 각각 ConnectionFacotry와 RedisTemplate 등의 빈을 등록했습니다. 그럼 Session과 Cache 전용의 빈들이 같은타입으로 2개씩 생성되기 때문에, 적절한 빈을 사용하기 위해 name 값을 적절히 넣어주고, 사용할 땐 @Qualifier로 빈 이름을 명시해주었습니다.

## 캐시모듈에 redisTemplate 대신 redisTemplateFinder를 주입
[캐시 모듈](https://github.com/leehyeonmin34/dambae200/wiki/%EC%BA%90%EC%8B%9C-%EB%AA%A8%EB%93%88%EB%A1%9C-%EA%B0%84%ED%8E%B8%ED%95%98%EA%B2%8C-%EC%BA%90%EC%8B%9C%EC%99%80-DB-%EC%97%B0%EA%B3%84-%ED%99%9C%EC%9A%A9) 에도 변화가 필요했습니다. 기존엔 redisTemplate이 하나였기 때문에 캐시모듈에 redisTemplate을 주입해서 내부적으로 redisTemplate을 사용했었는데, 지금은 RedisTemplate이 세션용, 캐시용으로 총 2개가 되었습니다. 그래서 redisTemplate을 주입하는 방식을 유지하면 세션 전용 캐시모듈, 일반 캐시 전용 캐시모듈 빈을 직접 등록해야했고 사용하는 측에선 해당 캐시타입이 어떤 캐시모듈을 사용하는 지 구분해서 주입받아야하기 떄문에 모듈 사용 시 불편함을 초래합니다. 특정 캐시타입을 다른 레디스 서버를 사용하게끔 바꾸려면, 관련 캐시모듈 사용 부분을 모두 수정해야하기도 합니다.

그래서 캐시모듈에 RedisTemplate을 직접적으로 주입하지 않고, [redisTemplateFinder](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/service/RedisTemplateFinder.java) 라는 빈을 주입받아, 캐시타입이 Session이라면 Session 전용 RedisTemplate을, 아니라면 Cache전용 RedisTemplate을 사용할 수 있게하는 구조를 택했습니다. 덕분에 캐시모듈을 사용하는 입장에선 이 캐시타입이 어떤 redisTemplate을 사용해야하는지 알 필요가 없어졌습니다.


```java
// CacheModule 중
public <K, V> V get(CacheType cacheType, K key){
        // redisTemplateFinder를 통해 캐시타입을 기준으로 적절한 redisTemplate을 얻어옴
        ValueOperations ops  = redisTemplateFinder.findOf(cacheType).opsForValue();
        String cacheKey = getCacheKey(cacheType, key);
        return (V)ops.get(cacheKey);
        }
```


## 캐시타입에 맞는 레디스 템플릿을 어떻게 맞추지?

RedisTemplateFinder이 캐시타입을 기준으로 적절한 redisTemplate을 찾아주게 되는데, 어떻게 할 지 고민이 되었습니다.

### 캐시타입으로 직접 분기
처음엔 아래와 같이 캐시타입별로 분기를 나눠 레디스 템플릿을 직접 리턴하는 식으로 했습니다.
```java
// RedisTemplateFinder 중
public RedisTemplate findOf(CacheType cacheType){
        if (cacheType.equals(CacheType.SESSION_INFO))
        return sessionRedisTemplate;
        else return cacheRedisTemplate;
        }
```

하지만 이렇게 할 경우 캐시 타입이 추가되었을 때 이 분기 로직에 대해 인지하고 필요하다면 분기를 나눠주는 수정이 필요하게 되는데, 이 부분을 깜빡하고 그냥 진행하여 의도치 않은 서버에 저장될 수 있는 문제가 있었습니다.

### 캐시타입에 RedisTemplate Bean 이름을 명시하는 방법

위의 문제를 해결하기 위해, 캐시 타입을 추가할 때에 레디스 서버에 대한 정보를 명시하도록 하는 방식으로 진행했습니다. 이렇게 하면 캐시를 추가할 때 정확한 서버를 맵핑할 수 있습니다.

캐시타입엔 RedisServerType이라는 타입의 필드가 추가되었는데, 이 타입에는 해당 서버로 연결되는 RedisTemplate Bean의 이름을 명시했습니다.

```java
public enum CacheType {
    // 캐시타입에 레디스 서버타입 명시(마지막 인자)
    SESSION_INFO("SessionInfo", ONE_HOUR, RedisServerType.SESSION),
    CIGARETTE("Cigarette", ONE_DAY, RedisServerType.CACHE),
    ...
```

```java
public enum RedisServerType {
    // 레디스 서버타입에 redisTemplate Bean 이름 추가(마지막 인자)
    SESSION("session", "sessionRedisTemplate"),
    CACHE("cache", "cacheRedisTemplate")
    ;
    ...
}
```

RedisTemplateFinder에선 RedisServerType에 명시된 RedisTemplate bean 이름들을 이용해서 bean을 얻어와서 map에 담아둡니다. 그리고 findOf 메서드로 RedisTemplate을 조회할 땐, 인자로 들어온 캐시타입에 지정된 레디스 서버 타입을 key로 맵에서 조회하는 방식을 택했습니다.

이 방식은 bean 이름을 정확히 기재해야하지 않으면 문제가 될 순 있지만, 캐시가 추가되었을 때 확실히 저장될 서버를 명시할 수 있다는 장점이 있어 이렇게 진행했습니다.
```java
@Component
public class RedisTemplateFinder {

    private final ApplicationContext ac;
    private final Map<RedisServerType, RedisTemplate> redisTemplateMap = new HashMap<>();

    public RedisTemplateFinder(ApplicationContext ac) {
        this.ac = ac;
        
        // 모든 RedisServerType enum에 지정된 redisTemplateBeanName 값을 이용해 빈을 map에 저장해 놓는다.
        Arrays.stream(RedisServerType.values()).forEach(serverType -> {
            String redisTemplateBeanName = serverType.getRedisTemplateBeanName();
            RedisTemplate redisTemplate = ac.getBean(redisTemplateBeanName, RedisTemplate.class);
            
            // 해당 이름의 bean이 없으면 500 예외 발생
            if (redisTemplate == null)
                throw new UnhandledServerException(String.format("redisTemplate bean name: %s에 해당하는 redisTemplate이 없습니다. " +
                        "RedisServerType의 redisTemplateBeanName 값이나, redisTemplate들의 bean 이름을 확인해주세요", redisTemplateBeanName));
            
            redisTemplateMap.put(serverType, redisTemplate);
        });
    }

    // map에서 캐시타입에 맞는 RedisTemplate bean 찾아서 반환
    public RedisTemplate findOf(CacheType cacheType) {
        return redisTemplateMap.get(cacheType.getRedisServerType());
    }

}
```


# 레디스 설정 최적화

## maxmemory 설정
redis는 32bit 시스템이 아니면 기본적으로 최대 사용 가능 메모리 양에 제한이 없습니다. 기본적으로는 maxmemory 시 eviction 정책이 noeviction이기 때문에, 메모리 용량이 다 차면 에러를 발생시키게 되고, 만약 정책을 바꿨다해도 공간이 모자라면 가상메모리까지 스왑해가며 계속 데이터를 저장하게 됩니다. 이는 데이터를 계속적으로 저장하려는 목적이라면 괜찮을 수 있지만, 레디스를 캐시로 사용하고 있는 이 프로젝트에선 불필요하기 때문에 수정이 필요했습니다.

maxmemory값을 두 서버 모두 1GB로 제한함으로써 잘 안쓰는 데이터는 삭제되도록 했습니다.

## eviction 정책 설정
> 세션 캐시 : allkeys-lru <br/>
> 일반 캐시 : allkeys-lfu

maxmemory-policy, 즉 eviction 정책은 두 서버가 다르게 적용했습니다. 세션 정보가 만료되면 로그아웃이 되게 되는데, 최근 이용했다가 갑자기 로그아웃되면 사용자 입장에서 불편할 것 같아 근시성을 최우선으로 두고 allkeys-lru로 결정했습니다. 일반 캐시같은 경우엔 자주 사용되는 게 캐시되어 있는 게 DB 조회 횟수를 줄이기 때문에 빈도를 최우선으로 두고 allkeys-lfu로 결정했습니다. allkeys-XX 말고volatile-XX의 eviction 정책도 있었지만, expire set이 없을 땐 noeviction과 동일하게 작동해 에러를 발생시키기 때문에 allkeys-XX 정책을 사용했습니다.

