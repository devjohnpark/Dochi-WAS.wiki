## [Web-Application-Server](https://github.com/devjohnpark/Web-Application-Server/wiki)

- [[Overview]]
- [[How to use?]] 
- [[Sequence & Class Diagram]]

---

## 핵심 문제 해결

### 1. WAS 요청 처리 성능 개선
* [[1. 부하 테스트 환경과 통과 기준 설정]]
* [[2. 성능 분석과 개선 방향]]

### 2. 스레드
* [[1. 워커 스레드 풀 크기 확장 실험 후 다이니믹 워커 스레드 풀 구현]]
* [[2. 지속 연결 설정값 조절 실험으로 요청량 분산]]
* [[3. Blocking 병목 해소]]
* [[4. Virtual Thread 도입 후 성능 비교와 한계]]

### 3. HTTP 요청 처리 로직 개선
* [[1. 요청 처리 로직의 병목 지점 분석]]
* [[2. 요청 처리 로직의 병목 지점 개선]]
* [[3. 요청 처리 로직 병목 개선 전후 성능 비교]]
* [[4. HTTP 버전 확장성 설계 및 구현]]
* [[5. HTTP 입력 버퍼링 최적화와 역제어]]

### 4. TCP 연결과 해제 비용 줄이기

* [[1. Keep Alive 구현]]
* [[2. Keep Alive 구현 전후 성능 테스트 비교]]

### 5. HTTP부터 TCP까지 문제 해결

* [[1. Request line 읽기시 예상치 못한 EOF]]
* [[2. 서버가 응답을 보내기 전에 연결 종료]]
