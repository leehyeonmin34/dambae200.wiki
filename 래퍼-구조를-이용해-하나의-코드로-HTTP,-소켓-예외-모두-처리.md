# 문제 1 -  
HTTP 요청으로 발생한 예외는 @ExceptionHandler와 @ControllerAdvice가 붙은 클래스가 에러메시지를 생성해 HTTP 응답으로 내려주지만, 소켓 통신에서 예외가 발생하면 STOMP(소켓 통신 라이브러리)의 기본 에러 핸들러가 ERROR 프레임을 보내며 연결을 끊어버립니다. ‘중복된 회원 아이디’와 같은 비지니스 예외가 발생할 때마다 연결을 끊고 재연결을 하게 되면 불필요한 네트워크 비용이 발생하는 문제가 있었습니다. 

# 해결
그래서 권한 없음 등 연결을 끊지 말고 예외 응답을 반환해야할 때는 일반 MESSAGE 프레임에 담아서, 예외 메시지는 브로드캐스팅하지 않고 해당 사용자에게만 보내는 방식을 택했습니다.

요청 메시지를 처리하는 과정에서 발생하는 예외는 [@ControllerAdvice의  @MessageExceptionHandler](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/socket/exeption/GlobalMessageExceptionHandler.java)가 글로벌하게 처리하게 했습니다. 기존 HTTP 예외를 처리하는 코드를 그대로 소켓 용 @ControllerAdvice에 넣어줄 수도 있지만, 일단 코드 중복이 발생하는 것이고, 만약 HTTP용 @ControllerAdvice에서 다루는 예외가 추가되거나 코드가 바뀌면, 소켓 용 @ControllerAdvice에도 코드 수정이 필요해지는 문제가 있었습니다.

그래서, 소켓 용 @ControllerAdvice 내에 private inner class를 만들어, 기존 예외 처리 메서드를 Wrapping하는 메서드들을 정의하고, 소켓용 @ControllerAdvice의 메서드들은 그 메서드들을 사용함으로써, [기존 HTTP용 @ControllerAdvice에서 예외를 처리하던 방식](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/error/GlobalExceptionHandler.java)을 참조하면서 소켓통신에 맞게 처리해주었습니다. 이 때 소켓용 @ControllerAdvice에 예외처리 메서드를 제공하는 inner class와 HTTP용 @ControllerAdvice는 [같은 인터페이스](https://github.com/leehyeonmin34/dambae200/blob/main/src/main/java/com/dambae200/dambae200/global/error/GlobalExceptionHandlerInterface.java)를 구현함으로써, 두 클래스가 처리하는 예외 종류에 차이가 없게 유도했습니다.

<img width="1058" alt="스크린샷 2023-02-15 오후 12 48 25" src="https://user-images.githubusercontent.com/66104031/218924290-57ae44a8-64a6-4e27-a7d7-c5ee711e9ced.png">
