- 강의: Jenkins를 이용한 CI/CD Pipeline 구
  - https://www.inflearn.com/course/%EC%A0%A0%ED%82%A8%EC%8A%A4-ci-cd-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8/dashboard
- 강사: Dowon Lee


## 섹션 0. 과정 및 강의 내용 소개
과정 소개
04 : 06
## 섹션 1. DevOps와 CI/CD의 이해
8강 ∙ 1시간 10분
- Waterfall vs Agile
- Cloud Native Application의 구성요소
- CI/CD 자동화 도구의 이해
- CI/CD Work flow
- Jenkins 소개
- Jenkins 설치 및 설정
  - 초기 비밀번호 확인을 위한 로그 조회: `docker logs jenkins-server`
- 실습1-1) Docker 컨테이너로 Jenkins 설치하기
- 실습1-2) 첫번째 Item(Project) 생성

## 섹션 2. Jenkins를 이용한 CI/CD 자동화 도구의 사용
10강 ∙ 2시간 5분
- CI/CD를 위한 Git, Maven 설정
- Maven 프로젝트 생성
- 실습2) Git에서 코드 가져와서 빌드하기
- CI/CD 작업을 위한 Tomcat 서버 연동
- 실습3) Tomcat 서버에 배포하기
  - Plugins
    - Deploy to container
  - 빌드 후 조치
    - Deploy war/ear to a container
    - Jenkins에서 설정 시 localhost가 아니라, Docker Host(Windows, MacOS)의 IP address를 사용해야 한다. 
  - ![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/fd703a6f-e23f-4ff5-92d7-35d9ffbc230f)

- PollSCM 설정을 통한 지속적인 파일 업데이트
- SSH + Docker가 설치되어 있는 VM(컨테이너) 사용하기 (Updated: 2023-06-01)
  - Jenkins Plugin 설치: Publish Over SSH
  - SSH + Docker: Dind(Docker in Docker) 형태로 설치한다. => docker pull edowon0623/docker
    - Dind 구동: 섹션8 참조
  - ![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/ba0c1dab-4905-4238-aecb-f7b2827c2794)
  
- 실습4) Docker Container에 배포하기 ①
  - HOST_PC(8081) -> Docker(8080) -> DinD(8080)
  - ![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/3dcbccd8-bcb1-4614-b2f8-eabc0fcee9f2)

- 실습4) Docker Container에 배포하기 ②
  - docker build --tag=cicd-project -f Dockerfile .;
  - docker run -d -p 8080:8080 --name mytomcat cicd-project:latest
    - DooD일 경우에는 "-p 8080:8080"은 빼야 한다.

- Updated) VM 환경의 Docker에 배포하기 - Windows, MacOS(Intel chip)
![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/9707b1f2-e1d0-4f34-9438-e38cbd5539e7)


## 섹션 3. Jenkins + Infrastructure as Code 와의 연동
12강 ∙ 2시간 37분
- 섹션 소개
- Infrastructure as Code 개요와 Ansible의 이해
  - 시스템, 하드웨어 또는 인터페이스의 구성 정보를 파일(스크립트)을 통해 관리 및 프로비저닝
  - IT 인프라스트럭처, 베어 메탈 서버 등의 물리 장비 및 가상 머신과 관련된 구성 리소스를 관리
  - 버전 관리를 통한 리소스 관리
  - Ansible, Terraform, CHEF, puppet
  - Ansible
    - 여러 개의 서버를 효율적으로 관리할 수 있게 해주는 환경 구성 자동화 도구
      - Configuration Management, Deployment & Orchestration tool
      - IT infrastuction 자동화
    - Push 기반 서비스
    - Simple, Agentless
    - 할 수 있는 일
      - 설치: apt-get, yum, homebrew
      - 파일 및 스크립트 배포: copy
      - 다운로드: get_url, git
      - 실행: shell, task
- Docker 컨테이너로 Ansible 실행하기
  - docker pull edowon0623/ansible:latest
  - Windows) Ansible 컨테이너 실행 명령어 (방법1)
    - docker run --privileged -itd --name ansible-server -p 20022:22 -p 8081:8080 -e container=docker -v /sys/fs/cgroup:/sys/fs/cgroup edowon0623/ansible:latest /usr/sbin/init
    - 컨테이너에서 실행, /etc/sysconfig/docker 파일이 존재하지 않을 경우에는 아래의 vi, sed 명령어는 실행하지 않음)
      - $ vi /etc/sysconfig/docker
      - $ sed -i -e 's/overlay2/vfs/g' /etc/sysconfig/docker-storage
      - $ systemctl start docker
      - $ systemctl status docker
  - Windows) Ansible 컨테이너 실행 명령어 (방법2, 위 명령어로 실행되지 않을 경우) `<== 이 방법 사용`
    - docker run -itd --name ansible-server -p 20022:22 -e container=docker --tmpfs /run --tmpfs /tmp -v /sys/fs/cgroup:/sys/fs/cgroup:ro -v /var/run/docker.sock:/var/run/docker.sock edowon0623/ansible:latest /usr/sbin/init
    - 컨테이너에서 실행
      - $ systemctl status docker
  - docker network inspect bridge
  - ssh root@localhost -p 20022 (or docker exec -it ansible-server bash)
    - ansible --version
    - vi /etc/ansible/hosts
- Ansible 설정과 작동 과정
![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/f4e1f115-e96f-4c14-95a5-47cecc4a5c01)
![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/e66eecf5-da8f-4c0b-b53d-036571dceee3)
  - ssh-keygen
  - ssh-copy-id root@172.17.0.3  `==>docker-server`
  - ssh-copy-id root@172.17.0.4  `==>asible-server`
- Ansible 기본 명령어
- Ansible 모듈 사용
  - https://docs.ansible.com/ansible/2.9/modules/list_of_all_modules.html
  - Ansible Test
    - $ ansible all -m ping
    - $ ansible all -m shell -a "free -h"
    - $ ansible all -m copy -a "src=./test.txt dest=/tmp"
    - $ ansible devops -m yum -a "name=httpd state=present"
```
- name: Ansible Copy Example Local to Remote
  hosts: devops
  tasks:
    - name: copying file with playbook
      copy:
        src: ./sample.txt
        dest: /tmp
        owner: root
        mode: 0644
```
- Ansible Playbook 사용하기
  - 사용자가 원하는 내용을 미리 작성해 놓은 파일
  - ansible-playbook playbook-sample1.yml
- Jenkins + Ansible 연동하기
  - Jenkins 관리 > SSH Server
    - Ansible Server 등록 (Hostname: 172.17.0.4 Port:22)  `=>Jenkins와 Ansible은 Docker 내부에 같이 있으므로 22번 포트 사용`
- 실습5) Jenkins + Ansible Playbook 사용하기 ①
  - ansible-playbook -i hosts first-devops-playbook.yml --check

- 실습5) Jenkins + Ansible Playbook 사용하기 ②

- Ansible을 이용한 Docker 이미지 관리
  - Docker Hub에 업로드


- 실습6) Ansible Playbook으로 Docker 컨테이너 생성하기


## 섹션 4. Jenkins + Ansible + Kubernetes 와의 연동
14강 ∙ 2시간 54분
- 섹션 소개
- Kubernetes 소개
  - https://kubernetes.io/ko/docs/concepts/overview/what-is-kubernetes
  - https://landscape.cncf.io/
  - 오픈 소스 기반의 컨테이너화된 애플리케이션(워크로드와 서비스)의 자동 배포, 스케일링 등을 제공하는 관리 플랫
- Kubernetes 설치
  - Install Kubernetes Cluster
    - 참고: https://github.com/joneconsulting/k8s/blob/master/install/kubernetes_install.md
  - Install Minikube
- Kubernetes 기본 명령어
  ```
  kubectl get nodes
  kubectl get pods
  kubectl get deployment
  kubectl get services
  kubectl run sample-nginx --image=nginx --port=80
  kubectl describe pods sample-nginx
  kubectl delete pod/sample-nginx
  kubectl create deployment sample-nginx --image=nginx
  kubectl scale deployment sample-nginx --replicas=2
  kubectl delete deployment.app/sample-nginx
  kubectl apply -f sample1.yml
  ```
  - https://github.com/joneconsulting/jenkins_cicd_script/blob/master/k8s_script/sample1.yml
- Kubernetes Script 파일
  ```
  kubectl get pods -o wide
  kubectl exec -it sample-nginx -- /bin/bash
  ```
  ```
  apt-get update
  apt-get install -y curl wget
  hostname -i
  curl -X GET http://10.1.0.74
  ```
  ```
  kubectl create deployment nginx-depolyment --image=nginx
  kubectl expose deployment nginx-deployment --port=80 --type=NodePort
  kubectl delete service/nginx-deployment
  ```
  - https://github.com/joneconsulting/jenkins_cicd_script/blob/master/k8s_script/cicd-devops-deployment.yml
  - https://github.com/joneconsulting/jenkins_cicd_script/blob/master/k8s_script/cicd-devops-service.yml
  ```
  kubectl apply -f cicd-devops-deployment.yml
  kubectl apply -f cicd-devops-service.yml
  ```
  - http://localhost:32000/hello-world
  
- Kubernetes + Ansible 연동
![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/8b000ddc-8a4f-422f-9bdd-4b633c83d523)
  - K8s Master) create a deployment yaml file
  - Asnible Server) create  a playbook file for deployment
  - Ansible Server) execute a playbook file (for development)
  - Ansible Server) execute a playbook file (for service)
  - Windows에 SSH Server 설치
    - https://learn.microsoft.com/ko-kr/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell
    - https://www.lainyzine.com/ko/article/how-to-run-openssh-server-and-connect-with-ssh-on-windows-10/
    - Windows11에 Microsoft 계정으로 로그인 한 경우라면, ssh 접속 시 Microsoft 암호를 입력해야 한다.
  ```
  docker exec -it ansible-server bash
  ```

- Ansible에서 Kubernetes 제어하기
  ```
  ansible -i ./k8s/hosts kubernetes -m ping -u kt79j
  ansible windows -m win_ping
  ```
  - Ansible에서 Windows로 ssh-key-copy 문제점
    - https://www.inflearn.com/questions/686434/ssh-copy-id-%EC%97%90%EB%9F%AC-%EB%AC%B8%EC%9D%98  `=> 이 방법으로 안됨`

- Ansible playbook으로 Kubernetes Script 실행하기

- 실습7) Jenkins + Ansible + Kubernetes 연동하기 ①
  - C:\Program Files\Docker\Docker\resources\bin\kubectl.exe 
- 실습7) Jenkins + Ansible + Kubernetes 연동하기 ②
- 전체 CI/CD 자동화 프로세스 구성
![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/a7d28bd2-7868-465b-a19b-927d01e8657f)
  - Post-build Actions
    - SSH Server: ansible-host
    - Exec command
      - ansible-playbook -i ./k8s/hosts create-cicd-devops-image.yml --limit ansible-server
  - Post-build Actions
    - Build Other projects
      - Deploy on Kubernetes CD (CD job) => My-k8s-Project-using-Ansible
- 실습8) Jenkins를 이용한 CI/CD 자동화 파이프라인 구축하기 ①
- 실습8) Jenkins를 이용한 CI/CD 자동화 파이프라인 구축하기 ②
- Updated) VM 환경의 K8s에 배포하기 - Windows, MacOS(Intel chip)


## 섹션 5. Advanced Jenkins 사용 ① - Pipeline
8강 ∙ 1시간
- 섹션 소개
- Delivery Pipeline 사용
  - 빌드 후 조치 > Build Other Project 설정
  - Delivery Pipeline Plugin 설치
    - This plugin visualize Delivery Pipelines.
    - New View 생성 가능
- Jenkins Pipeline 스크립트 사용
  - Declarative 방식
  - Scripted(Groovy + DSL) 방식
  - 차이점
    - 시작 시 유효성 검사 유무
    - 특정 Stage 실행 가능 여부
    - 제어문
    - Option
    - ![image](https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/1e83e8c1-6ecc-47b2-8f74-6371226e7758)

- 실습9) Jenkins Pipeline 생성하기
- 실습10) Jenkins Pipeline 프로젝트 - Pipeline Syntax 사용
- 실습11) Jenkins Pipeline 프로젝트 - Maven build pipeline
```
pipeline {
    agent any
    stages {
        stage('Git clone') {
            steps {
                git 'https://github.com/joneconsulting/jenkins_pipeline_script';
            }
        }
...
```
- 실습12) Jenkins Pipeline 프로젝트 - Tomcat 서버에 배포
  - Pipeline Script에 Tomcat 배포 내용 추가 using Pipeline Syntax
    - Pipeline Syntax > Snippet Generator > deploy: Deploy war/jar to c container
- 실습13) Jenkins Pipeline 프로젝트 - Docker 컨테이너에 배포
  - Pipeline Script에 Docker 컨테이너 배포 추가 using Pipeline Syntax
    - Pipeline Syntax > Snippet Generator > sshPublisher: Send build artifacts over SSH



## 섹션 6. Advanced Jenkins 사용 ② - SonarQube, Multi nodes
8강 ∙ 1시간 14분
- SonarQube 사용하기
  - https://www.sonarqube.org
    - Code Quality Assurance tool -> Issues + Defect + Code Complexity
  - docker pull sonarqube
  - docker run --rm -p 9000:9000 --name sonarqube sonarqube
  - http://localhost:9000 (admin/admin -> admin/admin123)
- 실습14) SonarQube + Maven 프로젝트 사용하기
  - Maven Project에 Plugin 설정 추가
    - https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner-for-maven/
    - https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner-for-gradle/
  - SonarQube Token 생성
    - My Account > Secutiry > Generate Tokens(User Token 생성)
  - Maven에서 SonarQube 빌드
    - mvn sonar:sonar -Dsonar.host.url=http://IP_address:9000 -Dsonar.login=[the-sonar-token]
  - Windows Powershell 등에서 명령어 오류가 발생하면 다음과 같이 인용부호(작은따옴표)를 붙이고 실행
    - mvn sonar:sonar '-Dsonar.host.url=http://IP_address:9000''-Dsonar.login=[the-sonar-token]'
- 실습15) Bad code 조사하기
- Jenkins + SonarQube 연동
  - Manage jenkins -> Plugin Manager -> Avaiable
    - SonarQube Scanner for Jenkins
  - Manage Jenkins -> Manage Credentials -> Add Credintials
  - Manage Jenkins -> Configure System -> SonarQube servers (Jenkins 관리 -> System)

- 실습16) SonarQube 사용을 위한 Pipeline 사용하기
  - Pipeline Script에 SonarQube 추가하
- Jenkins Multi nodes 구성하기 - Master + Slaves
```
  stage('SonarQube analysis') {
    steps {
        withSonarQubeEnv('SonarQube-server') {
            sh 'mvn sonar:sonar'
        }
    }
  }
```
- 실습17) Jenkins Node 추가하기
  - Jenkins Slave
    - Remote에서 실행되는 Jenkins 실행 Node
    - Jenkins Master의 요청 처리
    - Master로부터 전달된 Job 실행
    - 다양한 운영체제에서 실행 가능
    - Jenkins 프로젝트 생성 시 특정 Slave를 선택하여 실행 가
  - Windows, MacOS intel chip) 
    - docker run --privileged --name jenkins-node1 -itd -p 30022:22 -e container=docker -v /sys/fs/cgroup:/sys/fs/cgroup --cgroupns=host edowon0623/docker:latest /usr/sbin/init
  - MacOS silicon chip, m1) 
    - docker run --privileged --name jenkins-node1 -itd -p 30022:22 -e container=docker -v /sys/fs/cgroup:/sys/fs/cgroup:rw --cgroupns=host  edowon0623/docker-server:m1 /usr/sbin/init
  - Jenkins Node에 JDK 설치
  ```
  yum install -y ncurses git
  yum list java*jdk-devel
  yum install -y java-11-openjdk-devel.x86_64
  ```
  - Master -> Slave간 ssh-copy-id
  - Jenkins 관리 -> Nodes : slave1 추가
  - My-First-Project > 구성 > Restirct where this project can be run > slave1 설정

- 실습18) Jenkins Slave Node에서 빌드하기
  - 동일 방법으로 신규 서버(slave2) 추가
  - My-Third-Pipeline 프로젝트 > Pipeline Script 수정
```
pipiline {
  agent {
    label 'slave1'
  }
...
```

## 섹션 7. 상용 클라우드 환경에 배포하기
11강 ∙ 1시간 36분
- 섹션 소개
00 : 47
- 배포를 위한 AWS Cloud 환경 구성하기
- 이미지를 이용하여 AWS EC2 생성하기
- 실습19) AWS EC2에 Jenkins 서버 설치하기
```
- https://maven.apache.org/download.cgi
- Maven 설치 (EC2에서 실행, Maven 버전은 변경될 수 있으니, 위 사이트에서 버전 확인 필요)
  sudo amazon-linux-extra install epel -y
  cd /opt
  ls -ltr
  sudo wget https://mirror.navercorp.com/apache/maven/maven-3/3.8.6/binaries/apache-maven-3.8.6-bin.tar.gz
  sudo tar -xvf apache-maven-3.8.6-bin.tar.gz
  sudo mv apache-maven-3.8.6-bin.tar.gz maven
  cd maven/
  vi ~/.bash_profile
  source ~/.bash_profile
-  .bash_profile 수정
  M2_HOME=/opt/maven
  M2=/opt/maven/bin
  PATH=$PATH:$M2:$M2_HOME
- https://pkg.jenkins.io/redhat-stable/
- Jenkins 설치 (EC2에서 실행)
  sudo amazon-linux-extra install epel -y
  sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
  sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
  sudo yum install jenkins
- Jenkins 상태 확인 및 시
  sudo systemctl status jenkins -> sudo systemctl start jenkins
- Jenkins 초기 암호 확인
  cat /var/lib/jenkins/secrets/initialAdminPassword
```
- 실습20) AWS EC2에 Docker 서버 설치하기
```
AWS의 EC2에 Docker Server 설치
  sudo amazon-linux-extras install epel -y
  sudo yum install –y docker
Docker Test
  docker –version
Start Docker 
  sudo usermod –aG docker ec2-user (인스턴스 재 접속)
  sudo service docker start
  docker run hello-world
```

- 실습21) AWS EC2에 Tomcat 서버 설치하기
```
https://tomcat.apache.org/download-90.cgi  (다운로드 가능한 최신 버전 확인 후 진행)
  apache-tomcat-9.0.68.tar.gz
AWS의 EC2에 Tomcat Server 설치
  sudo amazon-linux-extras install epel -y
  cd /opt
  wget https://mirror.navercorp.com/apache/tomcat/tomcat-9/v9.0.68/bin/apache-tomcat-9.0.68.tar.gz
  tar –xvzf apache-tomcat-9.0.68.tar.gz
  chmod +x /opt/apache-tomcat-9.0.68.tar.gz
  ln –s /opt/apache-tomcat-9.0.68/bin/startup.sh /usr/local/bin/tomcat_startup
  ln –s /opt/apache-tomcat-9.0.68/bin/shutdown.sh /usr/local/bin/tomcat_shutdown
```

- 실습22) AWS EC2에 Ansible 서버 설치하기
```
AWS의 EC2에 Ansible Server 설치
  sudo amazon-linux-extras install epel -y
  sudo yum install –y ansible
  ssh-keygen
  ssh-copy-id ec2-user@[ec2_ip_address] 
Ansible Test
  ssh ec2-user@[ec2_ip_address]
```

- 실습23) AWS EC2에 SonarQube 설치하기
```
EC2 인스턴스 타입 변경 
  t2.micro -> t2.small
SonarQube 설치
  sudo amazon-linux-extras install epel -y
  sudo mkdir /opt/sonarqube
  cd /opt/sonarqube
  sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-7.6.zip
  sudo unzip sonarqube-7.6.zip
  sudo chown -R ec2-user:ec2-user /opt/sonarqube/
SonarQube 실행
  ./bin/[사용하는 OS]/sonar.sh start
SonarQube 테스트
  http://[public ip address]:9000/ 
```

- 실습24) Jenkins를 이용하여 Tomcat 서버에 배포하기
  - Jenkins 관리 > Plugins > Deploy to container Plugin 설치
  - Jenkins 관리 > Tools > Maven > Add Maven
  - New Item > Maven Project > 빌드 후 조치 > Deploy war/ear to a container
 
- 실습25) Jenkins를 이용하여 Docker 서버에 배포하기
  - Jenkins 관리 > Plugins > Publish Over SSH 설치
  - Jenkins 관리 > System > SSH Servers > docker-server 추가
  - New Item > Maven Project > 빌드 후 조치 > Send build artifacts over SSH

- 실습26) Jenkins를 이용하여 Ansible 서버에 배포하기
- Jenkins 관리 > System > SSH Servers > ansible-server 추가

## 섹션 8. 실습 환경을 위한 필수 SW
9강 ∙ 1시간 22분
- 필수 SW 설치
  - https://github.com/joneconsulting/cicd-web-project
  - https://github.com/joneconsulting/jenkins_pipeline_script
- Docker Desktop 설치
  - 가상화: 사용
  - switch to windows containers => 사용하지 않는다.  
  ```
  docker image ls
  docker container ls ==> docker ps
  docker network ls
  ```
   
- Git 설치
  - 
- Tomcat Web Application Server 설치
  - https://tomcat.apache.org/download-90.cgi
  - [64-bit Windows zip](https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.83/bin/apache-tomcat-9.0.83-windows-x64.zip) ([pgp](https://downloads.apache.org/tomcat/tomcat-9/v9.0.83/bin/apache-tomcat-9.0.83-windows-x64.zip.asc), [sha512](https://downloads.apache.org/tomcat/tomcat-9/v9.0.83/bin/apache-tomcat-9.0.83-windows-x64.zip.sha512))
  - https://jdk.java.net/archive/  => 강의에서는 JDK 11 설치했음.
  - Tomcat Start: .\bin\startup.bat
  - Tomcat Stop:  .\bin\shutdown.bat
  - Tomcat Port: 8080 => 8088
    - conf/server.xml
  - 주석 처리: 
    - webapps/manager/META-INF/content.xml 
    - webapps/host-manager/META-INF/content.xml
  - role 정의
    - conf/tomcat-users.xml
  ```
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-jmx"/>
  <role rolename="manager-status"/>
  <user username="admin" password="admin" roles="manager-gui, manager-script, manager-jmx, manager-status"/>
  <user username="deployer" password="deployer" roles="manager-script"/>
  <user username="tomcat" password="tomcat" roles="manager-gui"/>
  ```
- SSH Server 설치
  - Dind(Docker in Docker): docker pull edowon0623/docker
  - Windows1) SSH 서버 (with 도커 + dind) 실행 명령어 (방법1)
    - docker run --privileged --name docker-server -itd -p 10022:22 -p 8081:8080 -e container=docker -v /sys/fs/cgroup:/sys/fs/cgroup edowon0623/docker:latest /usr/sbin/init
  - Windows2) SSH 서버 (with 도커 + dood) 실행 명령어 (방법2, 위 명령어로 실행되지 않을 경우)
    - docker run -itd --name docker-server -p 10022:22 -e container=docker --tmpfs /run --tmpfs /tmp -v /sys/fs/cgroup:/sys/fs/cgroup:ro -v /var/run/docker.sock:/var/run/docker.sock edowon0623/docker:latest /usr/sbin/init
  - Windows3) SSH 서버 (with 도커 + no_iptables) 실행 명령어 (방법3, 위 명령어로 실행되지 않을 경우, iptables 사용하지 않고 실행)
    - docker run -itd --name docker-server -p 10022:22 -e container=docker --tmpfs /run --tmpfs /tmp -v /sys/fs/cgroup:/sys/fs/cgroup:ro -v /var/run/docker.sock:/var/run/docker.sock edowon0623/docker:no_iptables /usr/sbin/init

  - SSH Server 접속: ssh root@localhost -p 10022 (P@ssw0rd)
    - systemctl status docker
    - systemctl start docker
      - vi /etc/sysconfig/docker
      - yum install -y iptables net-tools
      - sed -i -e 's/overlay2/vfs/g' /etc/sysconfig/docker-storage
- SSH Client 설치
  - Termius for Windows
- AWS EC2 인스턴스 생성
- AWS EC2 인스턴스 접속
  - aws coreetto 다운로드
    - sudo curl -L https://corretto.aws/downloads/latest/amazon-corretto-11-x64-linux-jdk.rpm -o aws_corretto_jdk11.rpm
  - jdk11 설치
    - sudo yum localinstall aws_corretto_jdk11.rpm.rpm
  - java 버전 확인
    - java -version
    - javac -version
  - 다운받은 패키지 삭제
    - rm -rf aws_corretto_jdk11.rpm
  - java 버전 변경
    - sudo /usr/sbin/alternatives --config java

- 강의를 마치며

## 섹션 9. Appendix
2강 ∙ 48분
- Windows환경에서 SSH+Docker 컨테이너 기동 시 발생하는 오류 해결
  - DinD(Docker in Docker) 방 -> DooD(Docker Out Of Docker) 방식
- Nodejs + PM2 애플리케이션 배포하기
27 : 07