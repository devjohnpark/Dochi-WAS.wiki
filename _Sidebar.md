## [Web-Application-Server](https://github.com/devjohnpark/Web-Application-Server/wiki)

- [[Overview]]
- [[How to use?]] 
- [[Sequence & Class Diagram]]

---

## 핵심 문제 해결

### 1. WAS 요청 처리 성능 개선
* [[1. Dochi WAS 부하 테스트 환경과 통과 기준 설정]]
* [[2. Dochi WAS 성능 분석과 개선 방향]]

### 2. 스레드
* [[1. ThreadPoolExecutor의 한계를 극복한 동적 확장 워커 스레드 풀 구현]]
* [[2. Blocking 오버헤드 제거 (Virtual Thread 도입, NIO 확장성)]]

### 3. HTTP 요청 처리 로직 개선
* [[1. 요청 처리 로직에서 병목 지점 분석]]
* [[2. 요청 처리 로직의 병목 개선]]

### 4. TCP 연결과 해제 비용 줄이기

* [[1. Keep Alive 구현]]
* [[2. Keep Alive 구현 전후 성능 테스트 비교]]

### 5. HTTP부터 TCP까지 문제 해결

* [[1. Request line 읽기시, 예상치 못한 EOF 반환값 이슈]]
* [[2. 서버가 응답을 보내기 전에 연결이 끊기는 이슈]]
