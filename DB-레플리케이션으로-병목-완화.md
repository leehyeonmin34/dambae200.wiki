> ### 요약
> DB 병목을 완화하기 위해 레플리케이션을 적용했습니다. 각 DB별로 DataSource 빈을 등록하고, AbstractRoutingDatasource를 이용해 트랜잭션의 readOnly 여부에 따라 DataSource를 동적으로 선택하도록 했습니다. 그리고 LazyConnectionDataSourceProxy를 사용함으로써 DataSource와 커넥션을 얻기 전에 미리 트랜잭션과의 동기화해서 AbstractRoutingDatasource에서 트랜잭션 정보를 제대로 불러와 적절한 DataSource를 선택하도록 했습니다.  

<img width="516" alt="스크린샷 2023-06-23 오후 2 09 58" src="https://github.com/leehyeonmin34/dambae200/assets/66104031/94314ec7-9fca-4f73-93ec-7da59dabe774">

# 레플리케이션?
쿼리가 정말 많아지면 어떡할까 하는 고민을 해봤습니다. 조사해보니 레플리케이션이란 걸 알게 되었습니다. 물론 Primary/Replica 서버 간 동기화 시간과 I/O처리와 락에 대한 오버헤드가 있긴 하지만, 이 프로젝트는 많은 사람이 이용하는 대용량 트래픽을 가정하고 진행하기 때문에 그런 상황에선 이렇게 해서라도 DB 병목을 줄이는 것이 성능상 이점이 있을 것 같아 적용했습니다.

> ###레플리케이션이란?
> 
> 쿼리의 대부분은 읽기 쿼리인데, 읽기 전용 DB를 따로 둠으로써 성능을 향상시키는 방식. 읽기쿼리는 replica DB로 보내고, 쓰기 쿼리는 primary DB으로 보내며, 새 내용이 replica로 보내져 두 DB 사이의 일관성을 유지합니다.

# readOnly에 따라 DataSource를 동적으로 결정
각 DB별로 다른 설정 값을 가진 DataSource 빈을 등록했습니다. 어떤 DataSource를 사용할지를 서비스 코드에서 정하게 되면 코드가 너무 복잡해지고 DB 클러스터를 구성함에 있어 관리가 어려워질 것 같았습니다. 그래서 AbstractRoutingDatasource 추상클래스를 상속해 트랜잭션이 ReadOnly라면 slave DataSource를, 아니라면 master DataSource를 쓰도록 동적으로 결정하도록 구현했습니다.

[🔗 코드](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/common/config/data_source/ReplicationRoutingDataSource.java)
```java
// 내가 구현한 AbstractRoutingDatasource의 구현체
protected Object determineCurrentLookupKey() {
        DataSourceType dataSourceType = TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? DataSourceType.SLAVE : DataSourceType.MASTER;
        return dataSourceType;
    }
```

# DataSource와의 Connection을 Lazy하게 생성
Spring에서 DataSource와의 커넥션을 형성하는 과정은 다음과 같습니다. 

>트랜잭션에 진입하는 순간 → TransactionManager 선택 → DataSource와의 Connection 획득 → 트랜잭션 동기화

즉 커넥션 획득 시점에는 트랜잭션이 동기화되어있지 않아있는 것입니다. 그러면 현재 스레드에 매핑된 트랜잭션의 정보를 불러올 수 없어서, 위의 AbstractRoutingDataSource 구현체에서 현재 트랜잭션이 readOnly인지 아닌지 알 수가 없어 데이터소스를 찾기위한 분기처리가 불가능합니다.

그래서 LazyConnectionDataSourceProxy를 사용함으로써, 트랜잭션 동기화를 먼저하고 난 뒤 커넥션을 얻도록 했습니다. 그러면 커넥션을 얻는 과정은 아래와 같아집니다.

>TransactionManager 선택 → Proxy Connetion 획득 → 트랜잭션 동기화 → 실제 쿼리를 활용할 때 Proxy Connection의 getConnection() 호출


[🔗 코드](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/common/config/data_source/RoutingDataSourceConfig.java)

# 트랜잭션 매니저, EntityManager 빈 직접 추가
JPA를 사용한다면 원래는 @EnableAutoConfiguration하면 알아서 DataSource, EntityManager, TxManager 등 빈을 생성합니다. 그런데 DataSource가 2개 이상이 되면 DataSource 빈을 자동으로 등록하지 않게 되기 때문에 이것들도 직접 등록해줬습니다.

[🔗 MyCustomJpaConfig](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/common/config/data_source/MyCustomJpaConfig.java)

