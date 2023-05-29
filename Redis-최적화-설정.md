# maxmemory, eviction 정책 설정
redis는 32bit 시스템이 아니면 기본적으로 최대 사용 가능 메모리 양에 제한이 없다. 기본적으로는 maxmemory 시 eviction 정책이 noeviction이기 때문에 에러를 발생시키게 되고, 만약 정책을 바꿨다해도 공간이 모자라면 가상메모리까지 스왑해가며 계속 데이터를 저장하게 된다. 이는 데이터를 계속적으로 저장하려는 목적이라면 괜찮을 수 있지만, 레디스를 캐시로 사용하고 있는 이 프로젝트에선 불필요하기 때문에 수정이 필요했다. 정책을 allkeys-lru로 설정하고, maxmemory값도 1GB로 제한함으로써, 잘 안쓰는 데이터는 삭제되도록 했다.

```shell
# redis.conf에 적어주었다
maxmemory 1gb
maxmemory-policy allkeys-lru
```