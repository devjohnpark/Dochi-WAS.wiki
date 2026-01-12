## 개요

Custom WAS의 요청 처리 코드르 봐도 병목이 발생할 지점은 명확히 보이지 않았다. 그래서 먼저 쉽게 관측할수있는 GC 모니터링부터 해서 확인해보고자하였다.

---
## 1. GC에 소요되는 CPU 사용량 모니터링 후 비교

VisualVM에서 실시간으로 CPU usage(JVM 프로세스의 CPU 사용량)과 GC activity(GC에 소요되는 CPU 사용량)를 모니터링 할수있다. 동일 부하테스트를 해서 Custom WAS와 Tomcat을 비교해보았다.

#### 1. Custom WAS

GC activity 약 2 - 6% 내외로 1분에 30 - 40번 급증감
![](https://i.imgur.com/NgToCuW.png)


#### 2. Tomcat

GC activity 약 5 - 8% 내외로 1분에 1번 급증감
![](https://i.imgur.com/3acLyrS.png)

#### 3. 비교 결과

분당 GC에 쓰인 CPU 사용량을 중간값으로 대략적인 계산을해보면 Custom가 Tomcat 보다 CPU를 GC에 쓰는 사용량이 약 21배 더 많다. 이릍 통해, Custom WAS가 Tomcat보다 CPU를 GC에 훨씬 많이 쓴다는 것을 알수있다. 

* Custom WAS: (2 + 6)/2  x (30  + 40) = 140
* Tomcat: (5 + 8)/2 x 1 = 6.5

Custom WAS는 **GC activity가 짧은 시간내에 빈번히 작게 튀는것**을 보니 **Young GC**가 많이 발생하는 것으로 추측되었다. **이는 요청을 처리할때마다 버려지는 객체가 많은것으로 생각되었다.** 실제 정확한 수치 파악을 위해 jstat으로 **GC 측정**과 **요청 처리 개수당 GC를 수행한 총 시간**을 계산해서 비교해볼려고했다.

---
## 2. 요청 처리당 GC 측정 후 비교

위에서 실시간 모니터링을 통해 GC에 CPU 사용량을 그래프를 확인해보니, GC activity가 짧은 시간내에 빈번히 작게 튀었다. 이는 요청을 처리할때마다 버려지는 객체가 많아서 Young GC가 많이 발생하는 것이라고 생각되었다. 이를 실제로 확인하기 위해서 **GC를 측정**하고 **요청 처리당 총 GC에 쓴 시간**을 측정할려고한다.

jstat으로 모니터링을 하면 Young GC, Full GC 횟수와 각 GC에 쓴 시간을 알수있다. 이를 통해 총 GC에 쓴 시간(GCT)도 계산할수있다. 이를 통해 요청 처리 개수당 GCT를 계산해서 Tomcat과 비교해볼수있다. 

#### 1. GC 모니터링을 위한 스크립트 작성

jstat의 `-gcutil` 명령어를 통해 5초 단위로 GC 통계를 로깅하는 스크립트를 작성하였다. 로깅 시간 주기가 짧으면 I/O 작업 때문에 WAS 성능에 저하가 되어 결과의 정확성이 꾀나 떨어질수있기 때문이다. 
```bash
PID=$(lsof -iTCP:8080 -sTCP:LISTEN -t 2>/dev/null | head -n1)
if [ -z "$PID" ] && command -v ss >/dev/null 2>&1; then
  PID=$(ss -ltnp 2>/dev/null | awk -v p=":8080" '$4 ~ p {gsub(/.*pid=/,"",$6); gsub(/,.*/,"",$6); print $6; exit}')
fi

if [ -z "$PID" ]; then
  echo "8080 포트를 리스닝하는 프로세스를 찾지 못했습니다."
  exit 1
fi

LOG="gcutil_$(date '+%Y%m%d_%H%M%S').log"

# jstat -gcutil 컬럼 
if [ ! -s "$LOG" ]; then
  printf "%-5s %-5s %-6s %-6s %-6s %-6s %-6s %-7s %-5s %-7s %-6s %-6s %-7s\n" \
    "S0" "S1" "E" "O" "M" "CCS" "YGC" "YGCT" "FGC" "FGCT" "CGC" "CGCT" "GCT" \
    >> "$LOG"
fi

while true; do
  row="$(jstat -gcutil -t "$PID" 5000 1 | sed -n '2p')"

  if [ -n "$row" ]; then
    trimmed_row=$(echo "$row" | awk '{for(i=2;i<=NF;i++) printf $i" ";}')

    printf "%-5s %-5s %-6s %-6s %-6s %-6s %-6s %-7s %-5s %-7s %-6s %-6s %-7s\n" \
      $trimmed_row >> "$LOG"
  fi
done
```

| 열 이름     | 의미                                                       |
| -------- | -------------------------------------------------------- |
| **S0**   | Survivor 0 영역의 현재 사용률                                    |
| **S1**   | Survivor 1 영역의 현재 사용률                                    |
| **E**    | Eden 영역의 현재 사용률                                          |
| **O**    | Old / Tenured 영역의 현재 사용률                                 |
| **M**    | Metaspace의 현재 사용률                                        |
| **CCS**  | Compressed Class Space의 현재 사용률                           |
| **YGC**  | Young GC(Young Generation Garbage Collection) 발생 횟수 누적 값 |
| **YGCT** | Young GC에 소요된 누적 시간                                      |
| **FGC**  | Full GC(Old Generation까지 수집하는 GC) 발생 횟수 누적 값             |
| **FGCT** | Full GC에 소요된 누적 시간                                       |
| **GCT**  | Young GC + Full GC의 누적 총 시간                              |

#### 2. Custom WAS GC 측정

```bash
S0    S1    E      O      M      CCS    YGC    YGCT    FGC   FGCT    CGC    CGCT   GCT
100.00 0.00  79.21  18.93  97.06  87.49  2      0.013   0     0.000   -      -      0.013
100.00 0.00  79.21  18.93  97.06  87.49  2      0.013   0     0.000   -      -      0.013
100.00 0.00  79.21  18.93  97.06  87.49  2      0.013   0     0.000   -      -      0.013

100.00 0.00  31.38  59.87  96.18  86.29  24494  14.517  204   9.226   -      -      23.743
100.00 0.00  31.38  59.87  96.18  86.29  24494  14.517  204   9.226   -      -      23.743
100.00 0.00  31.38  59.87  96.18  86.29  24494  14.517  204   9.226   -      -      23.743
```

* 총 요청 처리수: 2991133
* 요청 처리당 Young GC 횟수: (24494 - 2) / 2991133 = 0.00819
	* 테스트 시작 전 Young GC 횟수: 16
	* 테스트 종료 후 Young GC 횟수: 24494
* 요청 처리당 Full GC 횟수: 204 / 2991133 = 0.0000682
	* 테스트 시작 전 Full GC 횟수: 0
	* 테스트 종료 후 Full GC 횟수: 204
* 요청 처리당 GCT: (23.743 - 0.013) / 2991133 = 0.00000793
	* 테스트 시작 전 GCT: 0.013
	* 테스트 종료 후 GCT: 23.743

#### 2. Tomcat GC 측정

```bash
S0    S1    E      O      M      CCS    YGC    YGCT    FGC   FGCT    CGC    CGCT   GCT
100.00 0.00  49.35  96.57  97.75  90.43  16     0.084   0     0.000   -      -      0.084
100.00 0.00  49.35  96.57  97.75  90.43  16     0.084   0     0.000   -      -      0.084
100.00 0.00  49.35  96.57  97.75  90.43  16     0.084   0     0.000   -      -      0.084

57.60 0.00  36.87  68.30  97.28  86.58  484    10.976  13    2.485   -      -      13.461
57.60 0.00  36.90  68.30  97.28  86.58  484    10.976  13    2.485   -      -      13.461
57.60 0.00  36.90  68.30  97.28  86.58  484    10.976  13    2.485   -      -      13.461
```

* 총 요청 처리수: 2735844
* 요청 처리당 Young GC 횟수: (484 - 16) / 2735844 = 0.0001711
	* 테스트 시작 전 Young GC 횟수: 16
	* 테스트 종료 후 Young GC 횟수: 484
* 요청 처리당 Full GC 횟수: 13 / 2735844 = 0.00000475
	* 테스트 시작 전 Full GC 횟수: 0
	* 테스트 종료 후 Full GC 횟수: 13
* 요청 처리당 GCT: (13.461 - 0.084) / 2735844 = 0.00000489
	* 테스트 시작 전 GCT: 0.084
	* 테스트 종료 후 GCT: 13.461

#### 3. Custom WAS와 Tomcat GC 비교

| 구분                     | Custom WAS | Tomcat     | Tomcat 대비 Custom WAS 성능 차이 |
| ---------------------- | ---------- | ---------- | -------------------------- |
| **총 요청 처리 수**          | 2,991,133  | 2,735,844  | **약 1.09배 많음**             |
| **요청 처리당 Young GC 횟수** | 0.00819    | 0.0001711  | **약 47.9배 많음**             |
| **요청 처리당 Full GC 횟수**  | 0.0000682  | 0.00000475 | **약 14.4배 많음**             |
| **요청 처리당 GCT**         | 0.00000793 | 0.00000489 | **약 1.62배 큼**              |

Tomcat 대비 Custom WAS의 **요청 처리당 GCT**는 **약 1.6배** 컸다. 이는 요청을 처리하는데 GC 부하가 1.6배 크다는 것을 의미한다. 그리고 **GC 요소 중 가장 차이가 심한것**은 **요청 처리당 Young GC 횟수로 약 48배** 차이였다. 이는 요청 처리 직후 더이상 참조하지 않는 객체가 약 48배 많을수있다는 것이다. 이전의 VisualVM의 GC activity 그래프를 보고 예측한 결과가 맞다. 

**허나 이에 비해서 생각보다 GC가 차지하는 병목은 작았다.** GC가 전체 병목에서 차지하는 비율은 `총 GCT / 테스트 총 시간`이다. 따라서 **GC로 인한 병목**은 23.743 / 600 = 0.0395717 이므로 **약 4%** 이다. 최대치로 성능 개선을 하더라고 약 4% 밖에 RPS와 Tail Latency가 향상되지않을것이다. 따라서 이 문제를 개선한다고해서 성능에 조금의 개선만 있을수있다고 생각했다.

그렇지만 Young GC의 차이는 너무 컸으니 **요청마다 생성되고 제거되는 객체중**에서 어떤 객체가 과다 생성되는지 찾아볼 필요가 있었다. 그래서 실행중인 JVM에서 힙 메모리 상태를 스냅샷한 **힙 덤프(Heap Dump) 파일**을 떠서 분석**을 했다.

---
## 3. Heap Dump로 병목 객체 추적

#### 1. Heap Dump로 객체 추적하기

매순간 요청을 처리하는 WAS에서 요청을 처리할때마다 생성되는 객체는 GC 부하를 유발한다. 많은 트래픽을 받는 WAS는 요청 수에 따라 GCT 증가로인해 STW도 증가될수있다. 이로인해 애플리케이션 실행 자원인 CPU가GC 수행으로 인해 뺏길수있다.

따라서 VisualVM으로 힙덤프를 뜨고 객체의 개수가 높은 순으로 정렬한뒤, 요청 처리마다 생성되는 객체들을 추적해봐야한다. 그중에서 개선의 여지가 있는 것을 찾아 객체 생성을 최소화하는 방향으로 나갈려고한다.

부하 테스트에서 최대 동접자수에 도달 이후 Heap Dump를 파일을 뜨고 로컬에서 VisualVM에 로드 시켜 분석하였다.

#### 2. 객체의 개수를 내림 차순으로 파악

Heap Dump 파일을 객체 개수의 내림 차순으로 정렬하였다. WAS의 스레드 풀의 크기는 25개이므로 요청 처리에 필요한 핵심 객체는 각 25개가 존재한다. 요청 처리에서 사용되는 객체들은 성능을 위해 최대한 재활용되도록 구현했었다.
![](https://i.imgur.com/mACBaxE.png)

#### 3. 요청마다 생성되는 객체 찾기 

마찬가지로 요청 메세지의 헤더 필드를 저장하는 `RequestHeaders` 객체는 25개가 스냅샷되었다. 헤더 필드를 정규표현식으로 파싱한뒤에 `HashMap`의 key와 value를 각각 `String`으로 저장하도록 구현하였다. 따라서 이 `String` 객체는 매요청마다 생성되는 객체이다.
![](https://i.imgur.com/eKsrdqv.png)

설정한 테스트에서 전송되는 요청 메세지의 헤더 필드는 15개이므로 key와 value로 파싱 후 문자 디코딩해서 총 30개의 `String` 객체가 생성된다. 즉, 하나의 요청을 처리할때마다 30개의 `String` 객체가 생성되고 추후 GC를 통해 메모리 해제에 들어간다. 

해당 테스트에서 Custom WAS는 약 6345 RPS이므로 요청 헤더 필드만으로도 초당 6345 x 30 = 190350개 `String` 객체가 생성되고 추후 메모리 해제를 해야한다. 이 객체는 생존 기간이 짧아 Young GC 빈번이 발생하게하고 Young GCT(YGCT)를 증가시키게된다. 

따라서 **요청 처리마다 Young GC를 유발하는 객체의 생성 로직**을 시발점으로 코드를 분석해봐야했다.

---
## 4. 병목 지점의 코드 문제 분석

#### 1. 요청 처리마다 Young GC를 유발하는 객체의 생성 로직부터 파악

위에서 추적했던 **요청 처리마다 Young GC를 유발하는 객체의 생성 로직**부터 파악해보니 **요청 헤더 파싱 로직**에서 문제점이 있었다.

HTTP 요청 메세지를 수신 받앗을때 `processRequestLine()`와 `processHeaders()` 는 CRLF 단위로 문자 디코딩을 해서 생성한 `String` 객체를 반환받고 `addRequestLine()`와  `addHeaderLine()`에서 `String.split()`으로  파싱해서 아래의 헤더 요소로 나눠 `String`으로 저장하고있다.
* Request Line: method, request-uri(request-path, query-string), http version)
* Header Fields: name, value
```java
public class Http11RequestProcessor extends AbstractHttpRequestProcessor {  
    private static final Logger log = LoggerFactory.getLogger(Http11RequestProcessor.class);  
    private final ContentLengthValidator contentLengthValidator;  
  
    private final Http11RequestStream requestStream;  
  
    public Http11RequestProcessor(InputStream in, HttpReqConfig httpReqConfig) {  
        super(in, httpReqConfig);  
        this.requestStream = new Http11RequestStream(in);  
        this.contentLengthValidator = new ContentLengthValidator(sizeMonitor.getContentMonitor());  
    }  
  
    @Override  
    public boolean isProcessHeader(MessageSizeMonitor sizeMonitor) throws IOException, HttpStatusException {  
        return processRequestLine(sizeMonitor) && processHeaders(sizeMonitor);  
    }  
  
    private boolean processRequestLine(MessageSizeMonitor sizeMonitor) throws IOException, HttpStatusException {  
        String requestLine = requestStream.readHeader(sizeMonitor);  
        if (isEOFOnCloseWait(requestLine)) {  
            return false;  
        }  
        try {  
            request.addRequestLine(requestLine);  
            return true;  
        } catch (IllegalArgumentException e) {  
            throw new HttpStatusException(HttpStatus.BAD_REQUEST, e.getMessage());  
        }  
    }  
  
    private boolean isEOFOnCloseWait(String requestLine) {  
        return requestLine == null;  
    }  
  
    private boolean processHeaders(MessageSizeMonitor sizeMonitor) throws IOException, HttpStatusException {  
        String line;  
        while ((line = requestStream.readHeader(sizeMonitor)) != null) {  
            if (line.isEmpty()) {  
                return true;  
            }  
            request.headers().addHeaderLine(line);  
        }  
        throw new HttpStatusException(HttpStatus.BAD_REQUEST, "Unexpected end of stream while reading HTTP header");  
    }  
  
    // 생략
}
```

#### 2. 요청 헤더 파싱 로직의 문제점에 따른 비용 파악

위의 요청 헤더 파싱 코드에서 비효율적인 로직이 있는지 분석하였다. 다음의 3개의 문제에 따른 비용 발생하고있었다.

| 문제                                                                 | 비용                                                                             |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| 1. HTTP/1.1 요청 헤더의 파싱 편의를 위해 CRLF(`\r\n`) 단위로 문자 디코딩해서 `String` 생성 | 불필요한 `String` 객체 생성으로 **메모리 할당/복사/헤제 비용** 발생                                   |
| 2. 1번에서 생성한 `String`을 `split()`으로 헤더 요소 파싱                         | 1번 과정에서 수행했던 **헤더의 중복 순회 비용** 발생                                               |
| 3. 파싱한 모든 헤더 요소를 `String`으로 저장                                     | WAS 내부나 HTTP API에서 **실제로 접근하지 않는 헤더 요소인  `String` 객체의 메모리 할당/복사/헤제와 저장 비용 발생** |

![](https://i.imgur.com/clnFxsl.png)

실질적으로 해당 문제가 얼마만큼의 병목을 발생시키는지 측정해볼필요가있다. 그러므로 문제의 로직이 직접적으로 RPS에 얼마큼의 영향을 미치는지 판단하기위해서 CPU 실행시간을 측정해보았다.

#### 3. 요청 헤더 파싱 로직의 문제점에 따른 비용 측정

VisualVM의 CPU Sampler를 통해 요청 처리 메서드의 총 실행시간인 `Total Time`과 CPU 실행시간인 `Total Time(CPU)`을 측정할수있다. 이를 토대로 헤더 파싱 로직에서의 문제점들이 CPU 실행시간을 얼마만큼 잡아먹는지 측정해볼수있다.

다음은 소켓을 점유하는 하나의 워커 스레드에서 실행된 메서드들의 총 실행시간과 CPU 실행시간이다.
![](https://i.imgur.com/UGQZsLh.png)

이전의 헤더 파싱 로직에서의 문제점에 따른 비용을 측정하였다.
* 헤더 입력 버퍼링을 제외한 CRLF 단위로 문자 디코딩 후 `String` 생성 시간: `Http11RequestStream.readHeader()` - `BufferedSocketInputStream.read()` = 9282 - 3243 ms = 6039 ms
* Request Line을 정규표현식으로 파싱 시간: `addRequestLine()` = 13095 ms
* Header Field을 정규 표현식으로 파싱 시간: `processHeader`= 129116 ms

그러면 `헤더 파싱에 실행된 메서드의 총 CPU 실행시간`을 `워커 스레드에서 실행된 메서드의 총 CPU 실행시간`으로 나누면 `워커 스레드에서 헤더 파싱이 차지하는 총 CPU 실행 시간의 비율`을 알수있다.
* 헤더 파싱에 실행된 메서드의 총 CPU 실행시간: 6039 + 13095 + 129116 ms = 148250 ms
* 워커 스레드에서 실행된 메서드의 청 CPU 실행시간: 317090 ms
* 워커 스레드에서 헤더 파싱이 차지하는 총 CPU 실행 시간의 비율: 148250 / 317090 = 약 47%

이로써 **요청을 처리하는 워커 스레드에서 헤더 파싱이 차지하는 CPU 실행시간은 약 47%** 라는 것을 알게되었다. 물론 모든 워커 스레드가 47%는 아니지만 각 스레드마다 오차는 크지 않았다. 

이는 **CPU 실행 시간을 개선할 여지가 최대 약 47%란 것을 의미**한다. 따라서 주요 병목은 **요청 헤더를 문자열 기반으로 파싱 및 저장하는 로직**이란 결론을 내렸다. 현재 테스트 환경은 **단일 코어**이므로 **CPU 실행시간을 줄인 비율만큼 RPS가 향상되고 그에 따른 Tail latency 개선**도 기대해볼수있다.

---
## 5. 병목 지점 분석 과정 정리

결론적으로 Custom WAS의 주요 병목은 **요청 헤더를 문자열 기반으로 파싱하고 저장하는 로직**이었다. 이 로직으로 인해 워커 스레드 CPU의 약 47%를 차지하고있었다.

1. 요청 처리 코드만으로는 명확한 병목 지점을 특정하기 어려움
2. 쉽게 관측 가능한 GC 사용량 모니터링 수행
3. jstat으로 요청당 GC 측정과 비용 계산
4. Heap Dump 분석으로 Young GC 유발 객체 확인
5. 코드 레벨에서 Young GC 유발하는 객체의 생성 로직 파악
6. 요청 헤더 파싱 방식의 문제 발견 후 비용 파악
7. 문제 로직의 CPU 실행시간을 측정해서 병목 비용 계산
8. 문제 로직이 총 CPU 실행시간의 약 47%를 차지하여 병목 지점 확정

---