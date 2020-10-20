***
## 정의<br>
쿠버네티스(Kubernetes A.K.A Kube) : 도커 오케스트레이션

def : 컨테이너를 쉽고 빠르게 배포, 확장, 그리고 관리를 자동화 해주는 오픈소스 플랫폼<br>
-> Linux 컨테이너 작업 자동화 오픈소스 플랫폼

***

## 특징<br>
1. **[서비스 디스커버리](https://bcho.tistory.com/1252)(Service Discovery)** & **[로드 밸런싱](https://nesoy.github.io/articles/2018-06/Load-Balancer) (Load Balancing)**<br>

- Service Discovery<br>
> ![Service_Discovery](https://i.imgur.com/lGs7lwF.png)<br>

- Load Balancing<br>
> ![Load Balancing](https://i.imgur.com/5WCRTk0.png)<br>

2. **[스토리지 오케스트레이션](https://storageos.com/orchestrated-storage-containers)**<br>
   * 로컬, 클라우드 등 원하는 저장소 시스템을 자동으로 탑재 가능

3. **자동화된 롤아웃, 롤백**
   * 배포된 컨테이너를 원하는 상태(버전)으로 되돌릴 수 있으며, 배포용 컨테이너를 생성 후 기존 리소스를 적용 가능.

4. **자동화된 빈 패킹 (bin packing)**
   * CPU, Memory 필요조건을 입력하면, 쿠버네티스는 컨테이너를 노드에 맞춰 리소스를 효율적으로 사용.

5. **자동화 복구**
   * 실패한 컨테이너를 재시작 또는 교체하고, 일련의 과정을 서비스 준비가 끝날 때까지 클라이언트에게 알려주지 않음.

6. **암호키와 구성관리**
   * 컨테이너를 재구성하지 않고, 스택 구성 시 SSH 혹은 토큰과 같은 암호키의 노출없이 앱 구성, 배포 및 업데이트 가능.