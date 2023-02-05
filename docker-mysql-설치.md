# 제목 : docker에 mysql 설치
# 내용 :
- [명령어]
- add mysql image : docker pull mysql
- check image : docker images
- run docker's mysql : docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=<password> -d -p 3306:3306 mysql:latest
- check docker's container : docker ps -a 
- stop mysql docker container : docker stop mysql-container
- start mysql docker container : docker start mysql-container
- restart mysql docker container : docker restart mysql-container
- MySQL Docker Cotainer 접속 : docker exec -it mysql-container bash

### 참고사항 :
- docker status : exit - Exited는 중지된 상태, Up은 실행중인 상태
- exit 중인 상태 일괄 삭제 : docker rm -v $(docker ps -a -q -f status=exited)