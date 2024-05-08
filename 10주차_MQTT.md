# 목차
* MQTT
* 실습
  * 초음파 센서 거리 측정
* 후기

# MQTT란?

# 실습
## 1. 초음파 센서 거리 측정

### 초음파 센서
> 음파 파동을 사용하여 거리를 측정하는 센서이다. 

### 회로 연결
![스크린샷 2024-05-08 141245](https://github.com/sookite22/SmartDivice_24/assets/162407612/edc8e68d-75f2-4810-acce-eb703ef178a7)

### 코드 작성
```cpp
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

### 결과 확인
* 시리얼 모니터를 통해 결과를 확인한다. 
![스크린샷 2024-05-08 142124](https://github.com/sookite22/SmartDivice_24/assets/162407612/816b5297-4773-4ab8-b389-1d7871c3e312)

* 센서에 손을 대보면 1초 간격으로 초음파 센서와 물체와의 거리가 측정되는 것을 확인할 수 있다. 



# 후기
 