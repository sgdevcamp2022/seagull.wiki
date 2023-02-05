- ⭐️ 제목 : aws docker 서버 구축

- ⭐️ 작업 내역 :
- ### Docker Image를 생성해서 Docker Hub를 통해 EC2에 실행할 수 있는 환경 만들기

- [ 명령어 ]
- 모든 패키지 업데이트 : sudo yum update -y
- 도커 설치 : sudo yum install docker -y
- 도커 버젼 확인 : docker -v
- 도커 실행 : sudo service docker start
- 도커 그룹에 관리자 추가 : sudo usermod -aG docker ec2-user
- 도커 명령어 테스트 : docker run hello-world

- [ 대략적인 과정 ]
- 도커파일 빌드 후 도커 이미지 파일 생성
- 도커 이미지 파일을 도커 허브에 푸시
- EC2에서 도커 허브에 존재하는 이미지 파일을 PULL
- docker run 명령어를 통해 도커 이미지 파일 실행

