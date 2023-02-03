# 문제점
- 스프링 부트에서 허가 받지 않은 주소에 대한 접근을 제한함

# 시도한 방법
- 허용해주는 origins 를 * 로 모두 접근 가능하게 변경
- * 로 접근 허용해주는 패턴은 허용하지 않음
- 특정 url을 지정해주는 방식으로 해결

# 해결 방법
- 컨트롤러와 웹소켓 연결해주는 곳에 특정 url을 허용해주는 코드를 작성
- <img width="949" alt="스크린샷 2023-02-03 오후 11 44 14" src="https://user-images.githubusercontent.com/63576379/216631813-336e0291-9f87-47e4-aa17-e62f9fcfe39e.png">
- <img width="776" alt="스크린샷 2023-02-03 오후 11 46 27" src="https://user-images.githubusercontent.com/63576379/216632287-319292fd-d2ab-42a6-9184-20e5db9e0702.png">

