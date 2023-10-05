@Transactional은 해당 영역을 기준으로 DB에 락을 걸어 다른 스레드의 요청을 Blocking합니다. 그래서 저는 동시성을 높이기 위해 @Transactional의 범위를 최소화했습니다.

최소화된 영역의 @Transactional 메서드는 다른 클래스에 정의해 Self-Invocation 문제를 피했습니다.

[메인 서비스 클래스에서 트랜잭션 서비스를 주입받아 메서드 호출]

```java
    public DeleteResponse deleteStore(final Long id){

        Store store = repoUtils.getOneElseThrowException(storeRepository, id);

        storeTransaction.deleteStoreTransaction(store); // 트랜잭션 전용 서비스의 메서드

        storeNotificationGeneratorAndSender.generateAndSend(store, StoreNotificationType.STORE_DELETED);

        return new DeleteResponse("store", id);
    }

```
<br />
[트랜잭션 서비스 내부]

```java
@RequiredArgsConstructor
@Component
public class StoreTransaction {

    private final StoreRepository storeRepository;
    private final UserRepository userRepository;
    private final AccessRepository accessRepository;
    private final RepoUtils repoUtils;
    private final CigaretteOnListRepository cigaretteOnListRepository;
    
    ...
    
    @Transactional
    public void deleteStoreTransaction(final Store store){

        // 관련 엔티티 삭제
        accessRepository.deleteAllByStore(store);
        cigaretteOnListRepository.deleteAllByStore(store);

        //해당 엔티티 삭제
        storeRepository.delete(store);
    }
```