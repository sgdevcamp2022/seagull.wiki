- 이미지 받아오기 : docker pull redis 
- 이미지 확인 : docker images
- 레디스 이미지를 컨테이너 생성 : docker run --name some-redis -d redis
- 생성된 컨테이너 확인 : docker ps -a
- 생성된 컨테이너 실행 : docker start some-redis
- 레디스 네트워크 생성 : docker network create redis-net, docker network ls
- 레디스 컨테이너에 접속 :  
1. docker run --name redis-server -p 6379:6379 --network redis-net -d redis redis-server --appendonly yes
2. docker run -it --network redis-net --rm redis redis-cli -h redis-server

[ replica error ]
- config set slave-read-only no
- config set slave-read-only yes
- 임시방편으로 no를 사용하나 yes에서 변경하면 안됨



