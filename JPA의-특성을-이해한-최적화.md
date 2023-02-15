N + 1 문제의 해소를 위해 지연로딩을 기본으로 하고 필요 시에만 즉시로딩을 사용하고, 즉시로딩 필드엔 [nullable = false] 옵션을 줌으로써 외부 조인보다 성능이 좋은 내부 조인이 사용 되게끔 하고, JPQL 사용 시엔 FetchType이 적용이 안되기 때문에 즉시 로딩을 사용하고자 할 때 fetch join을 사용해 즉시 로딩이 일어나게끔 했습니다.

```java
public interface CigaretteOnListRepository extends JpaRepository<CigaretteOnList, Long> {

    List<CigaretteOnList> findAllByCigaretteId(Long cigaretteId);

    void deleteAllByStore(Store store);

    boolean existsByStoreIdAndCigaretteId(Long storeId, Long cigaretteId);

    // fetch join으로 즉시 로딩
    @Query("select co from CigaretteOnList co join fetch co.store st " +
            "join fetch co.cigarette c " +
            "where st.id = :storeId " +
            "order by co.displayOrder asc")
    List<CigaretteOnList> findAllByStoreIdOrderByDisplay(@Param("storeId") Long storeId);

    @Query("select co from CigaretteOnList co join fetch co.store st " +
            "join fetch co.cigarette c " +
            "where st.id = :storeId")
    List<CigaretteOnList> findAllByStoreId(@Param("storeId") Long storeId);
}
```

@Transactional이 적용된 영역을 최소화함으로써 DB Lock과 영속성 컨텍스트와 관련한 문제를 최소화하고, 읽기용 트랜잭션엔 [readOnly = true]를 설정해서 DB 변경과 flush를 위한 오버헤드를 줄였습니다.