### Mac에서 Ubuntu on Docker 설치와 ssh 서버 기동

**​​1 docker desktop 설치**
* https://www.docker.com/ 에서 다운로드 후 install

**2 ubuntu 다운로드 및 ssh 설치**
* ubuntu 이미지 검색   [ `docker search ubuntu` ]
* ubuntu 다운로드 [` docker pull ubuntu` ]
* 컨테이너 생성 및 실행    
          docker run (<옵션>) <이미지 식별자> (<명령어>) (<인자>)    
          [ ` docker run -i -t --name k_ubuntu -p 2222:22 ubuntu /bin/bash` ]    
          -i : 사용자가 입출력 할 수 있는 상태    
          -t : 가상 터미널 환경을 에뮬레이션(https://www.daleseo.com/docker-run/)    
          –name : 컨테이너의 이름지정    
           => Host포트 2222로 변경하여 포워딩    
                 (22 기본포트로 하면 created상태로 되고 이미 사용 포트로 오류발생)    
* 도커 접속 [ `docker attach k_ubuntu` ]
* 도커 상태확인 [ `docker ps -a `]
* ssh 설치/기동 on ubuntu    
[`apt update`]     
[`apt install openssh-server`]     
[`service ssh start`]    
* ifconfig 설치 ip확인    
[`apt install net-tools`]    
[`ifconfig`]    
* vi 설치    
[`apt install vim`]    
* ssh 설정변경
[`vi /etc/ssh/sshd_config`]   
  >> port 22    
  >> PubkeyAuthentication yes    
  >> PasswordAuthentication yes   
 `service sshd restart`    
* 계정생성    
[`adduser joseph`]

**3 mac에서 접속**
* ssh 기동 [ `ssh joseph@localhost -p 2222` ]
