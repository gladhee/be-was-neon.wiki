HTTP/1.1 메세지의 기본 구조는 다음과 같이 정의된다

```bnf
HTTP-message = start-line
               *( header-field CRLF )
               CRLF
               [ message-body ]
```

- start-line
    
    요청이면 request-line, 응답이면 status-line이 위치
    
- header-filed
    
    Header 이름과 값이 쌍으로 표현
    
- CRLF
    
    캐리지 리턴(CR, %x0D과 라인피드(LF, %x0A)가 조합된 줄바꿈을 의미
    
- message-body
    
    선택적인 본문 데이터
    

## Start-Line

(A) Request-Line 요청메시지

```bnf
request-line = method SP request-target SP HTTP-version CRLF
```

(B) Status-Line 응답 메세지

```bnf
status-line = HTTP-version SP status-code SP reason-phrase CRLF
```

method: HTTP 메소드(ex, GET, POST, …)

```bnf
method = token
```

request-target: 요청 대상, 여러 형식 중 하나

```bnf
request-target = origin-form / absolute-form / authority-form / asterisk-form
```

HTTP-version: HTTP 버전 정보

```bnf
HTTP-version = "HTTP" "/" DIGIT "." DIGIT
```

## Header Fields

```bnf
header-field = field-name ":" OWS field-value OWS
```

field-name: 헤더 이름

```bnf
field-name = token
```

field-value: 헤더 값

```bnf
field-value = *( field-content / obs-fold )
```

• **obs-fold:** 오래된 형식의 헤더 줄 접음(folding) 규칙을 다루는데, 현재는 사용이 지양됩니다.

OWS: Optional White Space

```bnf
OWS = *( SP / HTAB )
```

SP, HTAB: 각각 공백(space, %x20)과 탭(horizontal tab, %x09)

## Token

```bnf
token = 1*tchar
```

```bnf
tchar = "!" / "#" / "$" / "%" / "&" / "'" / "*" / "+" / "-" / "." / "^" / "_" / "`" / "|" / "~" / DIGIT / ALPHA
```

DIGIT: 0~9 (%x30 ~ %x39)

ALPHA: A-X, a-z (%x41-%x5A, %x61-%x7A)

## Body

본문의 길이와 해석 방식은 두 가지의 주요 메커니즘에 의해 결정된다

### Content-Length (Non-chunked)

Server(or Client)가 메세지 본문의 길이를 미리 알고 있을 때 사용한다

```bnf
Content-Length: <Length>
```

헤더를 통해 본문이 몇 byte인지를 명시함

이 경우는 ABNF상으로 `message-body = *OCTET`  처럼 단순한 바이트 나열로 볼 수 있으며, 데이터 내용은 Application이나 Data-type에 따라 달라지므로 별도의 문법 규칙보다는 Content-Length의 숫자만큼의 8비트 데이터로 취급함

### Transfer-Encoding (Chunked)

메세지 본문 길이를 미리 알 수 없을 때 **Chunked**전송 인코딩을 사용

본문이 여러 개의 chunk(청크)로 나누어 전송되며 각 청크에 대해 ABNF규칙이 정의됨 (RFC 7230 sec.4.1)

```bnf
chunked-body   = *chunk
                 last-chunk
                 trailer-part
                 CRLF

chunk          = chunk-size [ chunk-ext ] CRLF
                 chunk-data CRLF

chunk-size     = 1*HEX
chunk-ext      = *( ";" chunk-ext-name [ "=" chunk-ext-val ] )
chunk-ext-name = token
chunk-ext-val  = token / quoted-string

chunk-data     = 1*OCTET
last-chunk     = "0" [ chunk-ext ] CRLF

trailer-part   = *( header-field CRLF )
```

- chunk-size
    
    각 청크의 크기를 16진수로 표현
    
- chunk-data
    
    지정된 크기만큼의 데이터
    
- last-chunk
    
    청크 전송의 끝을 나타내며, 크기가 **0**인 청크를 전송
    
- trailer-part
    
    메세지 본문 끝에 추가적인 헤더 필드를 전송할 수 있는 선택적 부분