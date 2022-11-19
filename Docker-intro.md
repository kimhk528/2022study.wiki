### Container
   - 시스템의 scale-in, scale-out 즉 확장과 배포를 쉽게 하기 위해서 OS위에 Container Engine을 올려서 Virtualization을 대체함
   - Application 실행환경을 통합구성하여 제공
   - 리눅스의 기능을 사용하여 탄생 ( 가상루트-chroot/ 리소스분리실행-namespace / HW할당-cgroup )
   - MSA와 DevOps에 유리함

### Container vs Container Image
   - 한개의 컨테이너는 독립적인 하나의 Application이다.
   - 컨테이너 이미지( base image Layer + Source image Layer + ... )는 file형태이고 컨테이너는 실행중인 Process이다.

### DockerFile
   - Container build = Create Container Image
   - top down 실행

   *  `FROM ubuntu` : ubuntu로 부터 이미지 생성
   *  `RUN apt-get install openssh-server` : FROM이미지 생성후 ssh 설치
   *  `CMD ["실행파일","매개변수1","..."]` : 컨테이너 시작후 실행 shell명령
   *  `ENTRYPOINT` : 컨테이너 shell명령 실행
   *  `COPY *.jpg /img/` : 모든 jpg파일 img디렉토리로 복사

    (exec) docker build -t ubunssh/volumn:0.5 .

    (exec) docker login

    (exec) docker push ubunssh/volumn:0.5

### Docker Registry
   - hub.docker.com
   - private registry => registry 컨테이너 구동

### Docker CLI
   - 검 색       : docker search 이미지명
   - 다운로드    : docker pull 이미지명
   - 다운목록출력 : docker images
   - 이미지삭제  : docker rmi 이미지명
   - 컨테이너생성 : docker create --name 컨테이너명 이미지명
   - 컨테이너실행 : docker start 컨테이너명
   - 컨테이너상태 : docker ps -a
   - 컨테이너다운생성실행 : docker run 이미지명
   - 컨테이너중지 : docker stop 컨테이너명
   - 컨테이너삭제 : docker rm 컨테이너명 
   - 컨테이너접속 : docker attach 컨테이너명 
   - 컨테이너재시작: docker restart 컨테이너명 


