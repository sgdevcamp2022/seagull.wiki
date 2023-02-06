- 이미지 받아오기 : docker pull redis 
- 이미지 확인 : docker images
- 레디스 이미지를 컨테이너 생성 : docker run --name some-redis -d redis
- 생성된 컨테이너 확인 : docker ps -a
- 생성된 컨테이너 실행 : docker start some-redis
- 레디스 컨테이너에 접속 :  docker run -it --network some-network --rm redis redis-cli -h some-redis

