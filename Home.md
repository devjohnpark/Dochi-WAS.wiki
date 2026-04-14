## Dochi WAS

* [[Overview]]
* [[How to use?]]
* [[Sequence & Class Diagram]]

---

## Core Problem Solving

### 1. Request Processing Performance Improvement

* [[1. 부하 테스트 환경과 통과 기준 설정]]
* [[2. 성능 분석과 개선 방향]]

### 2. Thread Pool and I/O Model Improvement

* [[1. 스레드 풀 증가 실험 기반 확장 스레드 풀 구현]]
* [[2. 지속 연결 설정값 감소 실험으로 요청량 분산]]
* [[3. Blocking 병목 해소]]
* [[4. Virtual Thread 도입 후 성능 비교와 한계]]

### 3. HTTP Request Processing Logic Improvement

* [[1. 요청 처리 로직의 병목 분석]]
* [[2. 요청 처리 로직의 병목 개선]]
* [[3. 요청 처리 로직의 병목 개선 후 성능 비교]]
* [[4. HTTP 버전 확장성 설계 및 구현]]
* [[5. HTTP 입력 버퍼링 최적화와 역제어]]

### 4. Reducing TCP Connection and Teardown Costs

* [[1. Keep Alive 구현]]
* [[2. Keep Alive 구현 전후 성능 테스트 비교]]

### 5. Problem Solving from HTTP to TCP

* [[1. Request line 읽기시 예상치 못한 EOF]]
* [[2. 서버가 응답을 보내기 전에 연결 종료]]
