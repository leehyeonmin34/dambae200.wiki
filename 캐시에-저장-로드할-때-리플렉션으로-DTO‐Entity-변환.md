> ### 요약
> 레디스에 캐시를 저장할 때 도메인 엔티티 그대로 저장하니 연관관계 필드가 프록시로 저장되는 문제가 있어서, 레플렉션을 이용해 캐시모듈에서 DTO-엔티티 변환 메서드를 호출하도록 수정했습니다. 그래서 캐시를 저장할 땐 DTO로, 꺼내올 땐 엔티티로 꺼내오는 게 가능하도록 했습니다.

# 문제
레디스에 캐시를 저장할 때 도메인 엔티티 인스턴스를 그대로 저장하니, 아직 로딩되지 않은 연관관계 클래스가 프록시 클래스로 저장되는데, 캐시를 꺼내볼 때는 이미 영속성 컨텍스트를 벗어난 시점이기에 지연로딩이 불가한 문제가 있었습니다. 그리고 캐시가 도메인에 결합되는점이나 보안 문제가 염려되었습니다.

# 캐시에는 별도 DTO로 저장
이 프로젝트에선 캐시에 접근할 때 제가 정의한 [캐시모듈](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/service/CacheModule.java) 을 사용하는데, 캐시를 저장할 땐 엔티티를 DTO로, 캐시를 불러올 땐 엔티티로 변환하는 로직을 추가했습니다. (DTO 그대로 저장하거나 불러오는 메서드도 존재)

```java
// 캐시, DB에 모두 저장
public <K, V, E> E writeThrough(CacheType cacheType
                                    , K key
                                    , E entity
                                    , UnaryOperator<E> dbWriteFunction
                                    , Class<V> valueClass
                                    , Class<E> entityClass){
    E saved = dbWriteFunction.apply(entity);
    // 캐시에 저장하기 전에 Entity를 Dto로 변환
    V dto = DtoConverter.toDto(saved, valueClass, entityClass); 
    put(cacheType, key, dto);
    return saved;
}
```


# 리플렉션으로 DTO/Entity 변환
[캐시 모듈](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/cache/service/CacheModule.java) 에선 키와 값 등 대부분의 인자 타입을 제네릭을 사용하고 있었습니다. DTO/Entity의 양방향 변환 메서드는 엔티티가 아닌 DTO [(예시)](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/domain/sessionInfo/dto/SessionInfoDto.java) 에 위치하는데, 제네릭을 사용하는 캐시 모듈에서는 DTO의 타입을 모르니 이 변환 메서드를 호출할 방법이 없었습니다. 변환 메서드를 정의한 인터페이스를 만들어 각 DTO가 이를 구현하자니, 각 DTO 내에서 static하게 구현할 수 없었고, non-static하게 구현하자니 변환메서드를 사용하기 위해 DTO를 인스턴스화해야하는 불편함이 있었습니다.

그래서 [DtoConverter](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/common/dto/DtoConverter.java) 클래스에서 DTO와 엔티티 클래스를 입력받고 변환 메서드를 리플렉션으로 적절한 변환 메서드를 호출하는 방식을 사용했습니다. 

# 남은 문제
아직 아래의 문제가 남아있긴 합니다.
- 엔티티와 1:1로 매핑되는 각 DTO는 무조건 변환 메서드를 구현해야 하는데, 각각 생성자와 static 메소드를 사용하기 때문에 구현을 강제하지 못합니다.
- 엔티티 저장용 캐시 메서드를 사용하면 넘겨진 타입에 매칭되는 DTO가 있는지 변환시점에 확인한다.

변환로직을 DTO가 아닌 변환 전용 클래스에 모아 두고 컴파일 시간에 @Entity가 붙은 모든 클래스의 이름에 대해 XXtoEntity, XXtoDTO 처럼 엔티티클래스명을 기반으로 변환 메서드를 작성하지 않으면 컴파일 오류가 나게끔 할 순 있을 것 같지만, 일단은 주의사항을 숙지하는 것으로 마무리합니다.

# 마무리
엔티티를 DTO로 변환함으로써 캐시를 좀 더 안정적이고 간결하게 사용할 수 있게 되었고 레플렉션을 직접 사용해 볼 수 있어서 의미 있던 리팩토링이었습니다.
