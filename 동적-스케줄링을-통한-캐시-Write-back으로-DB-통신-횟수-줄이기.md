# 문제
이 앱으로 한 번 담배 검수를 시작하면 1-2초에 1번씩 업데이트 요청을 보내게 됩니다. 그 때마다 DB에 반영한다면 응답 시간도 길어지고, 많은 사람들이 요청을 보내는 등 대용량 트래픽이 발생했을 시 DB 병목이 유발될 것이라 생각했습니다. 



# 해결
그래서 업데이트 서비스가 실행되면 DB에 바로 쓰지 않고, 캐시에 넣어놓고 주기적으로 DB에 반영시키는 방식을 코드 수준에서 구현했었습니다. ScheduledFuture, TaskScheduler를 이용해, 동적으로 스케줄링할 수 있는 [커스텀 스케줄러 서비스](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/scheduler/service/SchedulerService.java)를 만들었습니다. UPDATE가 발생하면 [Flushing(캐시 내용을 DB에 반영) 스케줄러](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/domain/cigaretteOnList/service/scheduler/CigaretteOnListFlushingSchedulerManager.java)를 작동시키고, [그 Flushing 스케줄러를 멈추는 스케줄러](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/domain/cigaretteOnList/service/scheduler/CigaretteOnListStopFlushingSchedulerManager.java) 또한 작동시킵니다. 캐시에 쌓인 데이터가 Flushing 스케줄러에 의해 주기적으로 DB에 반영하는 작업을 하며, 일정 시간 동안 Flushing이 발생하지 않으면 두 스케줄러를 모두 삭제하도록 구현했습니다.


<img width="100%" alt="스크린샷 2023-02-15 오후 1 19 27" src="https://user-images.githubusercontent.com/66104031/218929120-22155c33-9f71-45d0-8d43-2722dd9d89fd.png">

<img width="100%" alt="스크린샷 2023-02-15 오후 12 39 04" src="https://user-images.githubusercontent.com/66104031/218922847-c2c262d1-a840-41a6-a476-02048bef1671.png">



<br />

# 결국 철회했습니다
그런데, API 서버에 스케줄링 로직이 있고 그걸 그 서버의 스레드로 실행시킨다면, Scale-out 했을 때 모든 서버에서 불필요하게 스케줄링 스레드가 작동되게 되고, 사실 초당 0.5행 정도의 적은 쿼리이기 때문에 그냥 요청이 왔을 때 바로 DB에 적용하는 게 데이터 손실도 없고 동작도 더 깔끔하다 판단되어 이 기능은 적용하지 않기로 결정했습니다.

# 느낀 점
결국 철회하긴 했지만, 어떻게하면 캐시로 인한 부하를 줄일까하는 고민도 의미있었다고 생각하고, Scheduling도 처음 해보았는데 머릿속에 그린 구조를 구현해볼 수 있어서 재미있었습니다.