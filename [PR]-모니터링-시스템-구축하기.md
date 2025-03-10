시스템 운영 `안정성` 및 `성능`을 분석하고 `어느 지역에서 주문이 많이 발생하는지 파악해보면 어떨까?`에 대한 고민을 하게 되었고 시각화 자료가 필요하다고 느끼게 되었습니다. 그래서 모니터링 도구의 필요성을 느끼게 되었고, 아래의 도구를 사용하게 되었습니다.   

## 모니터링 도구와 구조도
![image](https://github.com/user-attachments/assets/a935f846-b1ab-4d47-9628-0d495a71e246)

- `Promtail` : 로그를 수집하고 필터링하여 Loki 에 전송하는 도구입니다.
- `Loki` : Grafana에서 제공하는 오픈소스 기반의 로그 집계 서비스로서 Promtail 과 함께 사용해서 로그를 수집하고 Grafana로 로그를 보여주는 도구입니다.
- `Prometheus` : 어플리케이션 메트릭을 수집하는 도구입니다.
- `Grafana` : `Loki`에서 수집한 로그 기록이나 `Prometheus`에서 수집한 메트릭 정보를 시각화해주는 도구입니다.

## 어떤 데이터를 시각화할까?
### 회원 서비스
회원 정보에 대한 `API 요청 현황`, `인증 처리 상태`, `회원 처리 시간` 의 메트릭 정보를 수집하여 대시보드를 구성했습니다.   
![image](https://github.com/user-attachments/assets/f2050a2a-2e5c-4b69-acec-98b1ea76124d)

### 주문 서비스
주문 정보에 대한 `주문 처리 현황`, `결제 연동 상태`, `주문 작업별 처리 시간`의 메트릭 정보를 수집하여 대시보드를 구성했습니다.   
![image (1)](https://github.com/user-attachments/assets/0628de08-eea1-46ff-9213-657112ed4f0c)

### 상점 서비스
상점 정보에 대한 `API 요청 현황`, `시스템 리소스 사용률`의 메트릭 정보를 수집하여 대시보드를 구성했습니다.   
![image (2)](https://github.com/user-attachments/assets/f789fb20-446d-4d1b-a1dd-d65faeeec2c4)

## 서버 별 어플리케이션 로그를 한 눈에 확인하기
오토 스케일링 그룹에 속해있는 서버의 어플리케이션 로그를 한 화면에서 확인할 수 있도록 구성했습니다.    
![image (3)](https://github.com/user-attachments/assets/0db4bc9e-3036-4bd5-8bbe-c91a1a384d83)   
![image (4)](https://github.com/user-attachments/assets/8a7d4766-2d8e-4a02-a2cd-3cadc6b75b8c)

## 어느 지역에서 주문이 많이 발생하는지 파악해보면 어떨까?
주문이 가장 많이 발생하는 지역 정보는 만약 시스템 실제 운영을 하게 된다면, 유의미한 정보가 될 것이라 생각했습니다. 그리고 트래픽이 적절하게 분배되어 들어오는지 확인할 수 있도록 대시보드를 구성했습니다.   
![image (5)](https://github.com/user-attachments/assets/f0bd7daa-1c8c-4a34-a5d3-c554b2ad55be)
