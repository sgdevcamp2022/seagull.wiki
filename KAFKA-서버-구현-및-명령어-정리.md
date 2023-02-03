# 도입 이유
- 실시간 채팅 시스템을 구현하기 위함

# STOMP가 아닌 KAFKA로 채팅 시스템을 구현하는 이유
- MSA 구조에서 서버가 여러개로 분할될 가능성이 있기 때문에 KAFKA를 도입

# 구현 과정
- [EC2, KAFKA]
- AWS EC2 서버를 구축하여 SSH로 원격 접속
- 해당 서버에 자바, KAFKA 설치
- Server.properties 를 EC2 ip로 설정해주고, 필요한 부분 주석을 제거
- Zookeper, Kafka 를 데몬 형태로 띄움
<br>
- [SpringBoot]
- KAFKA Produce,Consumer Configuration 작성
- ChatController : /publish를 POST로 받으면, KafkaTemplate 객체를 통해 send()
- 프로젝트 구조 <br>
<img width="233" alt="스크린샷 2023-02-03 오후 10 55 47" src="https://user-images.githubusercontent.com/63576379/216621153-c6d2502d-e52f-4cdf-a168-afe5c515e10b.png">
<br>

# 명령어 정리

- 토픽 생성
./kafka-topics.sh --create --bootstrap-server 3.34.161.56:9092 --replication-factor 1 --partitions 3 --topic kafka-chat

- 토픽 삭제
./kafka-topics.sh --delete --bootstrap-server 3.34.161.56:9092 --topic kafka-chat

- 토픽에 데이터 넣기 ( producer )
./kafka-console-producer.sh --bootstrap-server 3.34.161.56:9092 --topic kafka-chat

- 토픽에 있는 데이터 확인 ( consumer - 2번을 추가로 작업하면 실시간 폴링해 출력함 ) 
./kafka-console-consumer.sh --bootstrap-server 3.34.161.56:9092 --topic kafka-chat --from-beginning

- 토픽 확인
./bin/kafka-topics.sh --describe --bootstrap-server 3.34.161.56:9092 --topic kafka-chat

- 토픽 리스트 확인
./kafka-topics.sh --list --bootstrap-server 3.34.161.56:9092 



