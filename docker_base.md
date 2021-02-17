***
### 정의
- 컨테이너 기반의 오픈소스 가상화 플랫폼<br>

- 서버에서의 컨테이너는 프로그램, 실행환경을 추상화를 통해 동일한 인터페이스를 제공하고, 배포와 관리를 단순하게 한다.<br>
-> 백엔드 프로그램, DB서버, MQ등 다양한 프로그램을 추상화 할 수 있고 다양한 환경에서 작동될 수 있다.

***
### 특징

1. **CPU가상화를 통한 KVM, XEN을 통한 프로세스 가상화**. -> AWS, OpenStack 등 클라우드 서비스의 기반
   * 기존의 가상머신은 OS를 가상화함 : 매우 무거움, 운영측면에서 Overhead가 큼
   * 기본 네트워크 설정은 bridge라 퍼포먼스의 저하는 있지만, 네트워크가 중요한 환경에선 --net==host 옵션 사용.

> 도커와 Virtual Machine 구성 및 차이
> ![Docker Structure](https://imgur.com/jvVYj24.png)


2. **어디서든 동작가능** -> Linux, Windows, Data center, Cloud, Serverless, etc.

* 유사기능 : cgroups, LXC, Jail, Solaris Zones

***
### 이미지
- 컨테이너 실행에 필요한 파일과 설정값등을 포함, 이미지를 실행한 것이 '컨테이너'가 되고, 실행 시 바뀐 값은 컨테이너에 저장되고 이미지에는 영향을 끼치지 않음<br>
- 컨테이너를 구동하기 위한 모든 설정 정보는 이미지에 담겨져 있고, 컨테이너가 변해도 이미지는 변하지 않음.
- Docker Image를 공유할 수 있는 docker hub가 존재 : 악성 Image가 많으니 유의해야함

> Docker Image & Container<br>
> ![Docker Image](https://i.imgur.com/g7edMIn.png)

***
### Docker Image 만들기
- Image를 생성하기에 앞서 DockerHub에 계정이 없다면 계정생성 필수.
- docker tag \<Docker image name:tag name> <new image name:tag name>
- 이미지화 하려는 컨테이너를 중지 후 "docker push \<Docker Registry URL>/\<Image name>:<Tag>" 를 통해 Docker Hub에 Push 진행.