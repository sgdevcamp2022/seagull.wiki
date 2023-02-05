# 제목 : docker에 mysql 설치
# 내용 :
- [명령어]
- add mysql image : docker pull mysql
- check image : docker images
- run docker's mysql : docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=1234 -d -p 3306:3306 mysql:latest
- check docker's container : docker ps -a 
- stop mysql docker container : docker stop mysql-container
- start mysql docker container : docker start mysql-container
- restart mysql docker container : docker restart mysql-container
- mysql-container 접속 : docker exec -it mysql-container bash
- mysql 접속: mysql -u root -p

### 참고사항 :
- docker status : exit - Exited는 중지된 상태, Up은 실행중인 상태
- exit 중인 상태 일괄 삭제 : docker rm -v $(docker ps -a -q -f status=exited)
- 도커 이미지 삭제 : docker rmi [이미지id]

### 해결사항 : 
- 도커 MySQL exited(1) 에러
- 1. 로그 확인 : sudo docker logs mysql-container
- 2. 에러 내용 : ERROR] [Entrypoint]: Database is uninitialized and password option is not specified You need to specify one of the following as an environment variable:
- 3. mysql 비밀번호 오류 [ 컨테이너 삭제 후 재설치하여 해결 완료 ]