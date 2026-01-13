## Keep-Alive 구현 개요

#### 사전 질문: 왜 Keep-Alive를 구현했나?

[[Custom WAS의 Keep-Alive 구현]]에서 내가 개발한 WAS에 Keep-Alive(persistent connection) 기능을 추가해서 구현하였다.

일단 나는 WAS의 초기 모델을 구현했을때, HTTP Keep-Alive에 대해서는 이론적으로만 어느정도만 알고 있었다. 실제로는 어떻게 동작하는지는 몰랐었다.

내가 개발한 WAS를 크롬 브라우저로 테스트하기위해서 `index.html`파일을 `GET` 요청해보았다. 해당 `index.html`파일은 8개의 이미지 페이지 로딩이 필요했다. 
```html
<!DOCTYPE HTML>  
<html lang="en">  
<head>  
    <title>static content</title>  
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />  
</head>  
<body>  
Hello Client!  
<br>  
<img src="image1.png" alt="Example Image 1" />  
<img src="image2.png" alt="Example Image 2" />  
<img src="image3.png" alt="Example Image 3" />  
<img src="image4.png" alt="Example Image 4" />  
<img src="image5.png" alt="Example Image 5" />  
<img src="image6.png" alt="Example Image 6" />  
<img src="image7.png" alt="Example Image 7" />  
<img src="image8.png" alt="Example Image 8" />  
</body>  
</html>
```

크롬 브라우저로 요청을 날려보니, WAS에게 요청하기 위해서 병렬로 최대 6개의 연결을 맺는것을 로그로 확인하였다. 이때는 HTML 태그에 대해서 잘 알지 못했기 때문에 브라우저가 `index.html`요청에 의해서 여러개의 요청을 전송한다고 생각하지 못했다. **개발자 도구로 확인해보니 브라우저가 이미지(image1.png, image2.png, ...)에 대해서 개별적인 HTTP 요청을 보낸것을 알았다.** 

즉, 브라우저가 HTML 파싱 중 `<img src="...">` 태그로 확인하고 각 `src` 속성에 대해 개별적인 연결시도 후 요청을 한것이다.

이처럼 **HTML 안에 외부 리소스(이미지, CSS, JS 등)가 있으면, 각 리소스마다 별도 요청이 발생**하는 것을 깨달
았다. 이는 하나의 요청에 대해 필요한 리소스를 제공받기위해 여러 TCP 소켓 연결을 맺는다는 것이다.

그러면 TCP 연결과 해제를 위해서 **TCP 3/4 way handshake**를 해야된다. 이는 **패킷이 여러번 왕복해야되기 때문에 시간 비용이 많이 발생**한다. 그리고 파일 디스크립터(file descriptor)로 관리되는 소켓에 대해 **커널 자원 낭비**도 발생하게된다. 

이러한 문제점이 발생할거라는 인지를 하고 HTTP Keep-Alive 스펙에 대해서 알아보면서 WAS에 지속 연결(Persistent Connection)을 지원하도록 구현하였다.


#### 사전 질문 답 정리

* 기존에는 하나의 연결로 하나의 요청을 처리하였다. 
* 응답 메세지에 다른 리소스의 요청이 포함된다면 각 리소스마다 연결 맺어서 수행하게된다. 

응답 메세지에 포함된 여러 리소스를 하나의 연결로 처리하도록 Keep-Alive를 구현하였다.

---
## Keep-Alive 성능 테스트

#### 1. Keep-Alive 성능 차이 인지

TCP 연결/해제 비용 절감으로 인한 성능 차이 

#### 2. 성능 차이로 인한 어떠한 결과가 나올지 예상 (기대 효과)

* 평균 요청 처리량 증가: TCP 연결/해제 비용 절감으로 동일한 시간에 더 많은 요청을 처리할수 있을것이다.
* 평균 응답 시간 감소: 기존의 매 요청마다 발생했던 TCP 3 way handshake가 줄어드므로 응답 시간 또한 빨라질것이다.

#### 3. 성능 테스트 환경 설정

* **환경 조건**: 동일한 요청 수 / 동일한 시나리오 / Keep-Alive 적용 & 미적용 비교
	* **서버 설정**
		* 서버 하드웨어 사양: AWS t2.micro (free tier) 
		* 서버 운영체제: Ubuntu 24.04.2 LTS 
		* 서버 프로그램 사양 (BIO, Thread-per-client or connection Model)
			* min spare thread: 500
			* max thread pool size: 20000
		* 서버 Keep-Alive 설정: timeout 20s, max 100
		* 테스트 회수: 3번의 누적 테스트 진행 
	* **클라이언트 설정** (Apache Jmeter)
		* Threads (Users): 300
		* Ramp-Up Time (사용자를 몇 초에 걸쳐 점진적으로 시작): 1
		* 스레드당 요청수(Loop Count): 100
		* 총 요청 수: 300 × 100 x 3회 반복 = **90,000건**
		* 요청 대상
			* IP: Remote server address 
			* HTTP Method:  GET
			* Path: `index.html`(8개의 이미지 다운로드 포함)

#### 4. 성능 측정 결과 (Apache Jmeter - Summary Report)

* Keep-Alive 적용 성능 테스트 결과

![](https://i.imgur.com/xAaNQiM.png)

* Keep-Alive 미적용 성능 테스트 결과

![](https://i.imgur.com/nu0VxcE.png)

#### 5. 성능 측정 결과 요약

| 항목                    | Keep-Alive 적용 | Keep-Alive 미적용 | 개선율            |
| --------------------- | ------------- | -------------- | -------------- |
| 평균 응답 시간 (Average)    | 122.00 ms     | 313.00 ms      | **61.02% 감소**  |
| 최소 응답 시간 (Min)        | 4.00 ms       | 0.00 ms        | -              |
| 최대 응답 시간 (Max)        | 3480.00 ms    | 9407.00 ms     | **63.01% 감소**  |
| 초당 처리량 (Throughput)   | 930.71 req/s  | 415.10 req/s   | **124.21% 증가** |
| 수신 속도 (Received KB/s) | 678.60 KB/s   | 497.03 KB/s    | **36.53% 증가**  |
| 전송 속도 (Sent KB/s)     | 118.16 KB/s   | 41.75 KB/s     | **183.02% 증가** |
| 에러율 (Error%)          | 0.00 %        | 30.88 %        | **100% 감소**    |

1. 평균 응답 시간 (Average): 커넥션 재사용으로 인한 TCP 3 way handshake 절약 덕분에 약 **2.5배** 빨라졌다. 
2. 초당 처리량 (Throughput): 연결을 유지해 소켓 생성 및 제거를 줄여서 **2.24배 높은 처리량**을 달성하였다.
3. 최대 응답 시간 (Max): Keep-Alive 미적용 했을때는 **연결 생성/해제 오버헤드**로 인해 지연이 발생했지만, ON은 지연 요청도 눈에 띄게 줄어들어 최대 응답시간이 63.01% 감소하였다.
4. Keep-Alive 미적용했을때는 **에러가 30% 발생하였지만, 적용했을때는 하나도 발생하지 않았다. 이로써 WAS의 처리 안전성이 크게 향상된것을 알수 있다.**

이처럼 **Keep-Alive 구현해서 적용**한것은 **처리량**을 증가시키고 **안정성**과 **응답 속도**가 대폭 개선된것을 알수있다. (물론 요청하는 리소스에 따라 차이는 있다.)

