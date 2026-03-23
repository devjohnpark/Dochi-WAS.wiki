## [Web-Application-Server](https://github.com/devjohnpark/Web-Application-Server/wiki)

- [[Overview]]
- [[How to use?]] 
- [[Custom WAS 시퀀스 & 클래스 다이어그램]]

---

## 문제 해결 맥락 글

### 1. HTTP 요청 처리 성능과 HTTP 버전 확장성 개선

* [[1. Custom WAS 부하 테스트 환경과 통과 기준 설정]]
* [[2. Custom WAS 구현 후 성능 분석과 개선 방향]]
* [[3. Custom WAS 요청 처리 로직에서 병목 지점 분석]]
* [[4. Custom WAS 요청 처리 병목 개선을 위한 해결]]
* [[5. Custom WAS 요청 처리 병목 개선 전후 성능 비교]]

### 2. TCP 연결과 해제 비용 절감하기 위한 지속 연결 구현

* [[1. Custom WAS의 Keep Alive 구현]]
* [[2. Custom WAS의 Keep Alive 구현 전후 성능 테스트 비교]]

### 3. HTTP부터 TCP까지 문제 해결

* [[1. Custom WAS 요청 읽기 구현 이슈 (Request line 읽기시, 예상치 못한 EOF 반환값 이슈)]]
* [[2. Custom WAS의  Keep Alive 구현 이슈 (서버가 응답을 보내기 전에 연결이 끊기는 이슈)]]
