# 목차
* 통신 프로토콜
  * MQTT
  * CoAP
  * HTTP와 MQTT
    * Publish
* 실습
  * 초음파 센서 거리 측정
  * 초음파 센서값 Publish
  * 능동 부저 제어
* 후기

# 1. 통신 프로토콜
## 1.1. MQTT(Message Queuing Telemetry Transport)란?
> Machine-to-Machine(M2M) 및 IoT 응용 프로그램을 위해 설계된 경량 프로토콜이다. 이는 네트워크 대역폭과 전력을 효율적으로 사용할 수 있도록 최적화되어 있다. 
>> 주로 센서 데이터 수집, 제어 시스템, 실시간 모니터링 등의 IoT 및 M2M 응용 프로그램에서 사용된다. 이는 IoT 생태계에서 중요한 역할을 하고 있으며, 다양한 IoT 장치 간의 통신을 가능하게 한다. 

* MQTT 주요 특징
* __간편성:__ 발행-구독(Publish-Subscribe) 패턴을 기반으로 하며 간단한 프로토콜을 사용하므로 구현이 간단하고 이해하기 쉽다. 
* __경량성:__ TCP/IP 프로토콜 위에서 동작한다. 메시지 오버헤드가 작아 작은 장치와 저전력 디바이스에서도 사용 가능하며 IoT 장치와 같은 제한된 환경에서 유용하다. 
* __확장성:__ 다양한 플랫폼 및 언어에서 구현되어 있으며 여러 클라이언트와 브로커를 연결하여 확장성을 확보한다. 
* __신뢰성:__ 메시지의 전달을 보장하는 QoS(Quality of Service) 레벨을 제공한다. 클라이언트는 메시지 발행 시 QoS 레벨을 선택하여 신뢰성을 조절할 수 있다. 
* __유연성:__ 여러 프로토콜과 통합 가능하며 토픽(Topic)을 통해 메시지를 구분하고 필요한 기능을 추가할 수 있다. 

## 1.2. CoAP(Constrained Application Protocol)이란?
> 제한된 환경에서 동작하는 디바이스들 간의 효율적인 통신을 지원하기 위해 설계된 경량의 인터넷 프로토콜이다.
>> 주로 작은 디바이스들 간의 통신에 사용되며, 센서 네트워크, 스마트 홈, 산업 자동화 및 스마트 시티 등 다양한 IoT 응용 분야에서 활용된다. 이는 제한된 환경에서도 효율적인 통신을 가능하게 하여 IoT 발전에 크게 기여하고 있다. 

* CoAP 주요 특징
* 경량성: UDP(User Datagram Protocol)를 기반으로 하여 TCP보다 더 경량하고 적은 오버헤드를 가진다. 이는 제한된 리소스를 가진 디바이스에서도 적은 대역폭과 전력을 사용하여 효율적인 통신을 가능하게 한다. 
* RESTful: HTTP와 유사한 REST(Representational State Transfer) 아키텍처를 따른다. HTTP와 유사한 RESTful 인터페이스로 리소스를 요청하고 제어할 수 있다. 
* 프록시와 캐싱: HTTP와 마찬가지로 프록시 서버를 지원하여 네트워크에서 리소스를 중계한다. 또한, 캐싱 기능을 통해 리소스에 대한 요청을 캐시하여 네트워크 트래픽을 감소시킨다. 
* 신뢰성: Confirmable 메시지를 사용하여 메시지 전달 및 응답을 확인할 수 있다. 
* 보안: DTLS(Datagram Transport Layer Security)를 지원하여 데이터를 암호화하고 보호할 수 있다. 

## 1.3. HTTP와 MQTT
> MQTT와 HTTP는 모두 인터넷을 통한 통신을 위한 프로토콜이지만, 목적과 특징에서 차이가 있으며, 사용하는 상황에 맞게 적절히 선택되어야 한다. 예를 들어, IoT 디바이스 간 실시간 통신에는 MQTT가 적합하고, 웹 애플리케이션과의 상호작용에는 HTTP가 적합하다. 

* 통신 방식: 
MQTT: 발행-구독(Publish-Subscribe) 모델을 사용한다. 클라이언트가 '구독'하여 관심 있는 토픽의 메시지를 수신하거나, "발행"하여 메시지를 특정 토픽에 전달합니다.
HTTP: 요청-응답(Request-Response) 모델을 사용한다. 클라이언트가 서버에 요청을 보내고, 서버가 해당 요청에 대한 응답을 반환합니다.

* 헤더와 바디:
MQTT: MQTT 메시지에서 헤더에는 메시지 유형, 토픽 등의 정보가 포함, 바디에는 실제 데이터가 포함된다. 
HTTP: 헤더에는 요청 또는 응답에 대한 메타데이터가 포함, 바디에는 요청 본문 또는 응답 데이터가 포함된다. 

* 실시간 통신:
MQTT: 실시간 통신에 최적화되어 있다. 클라이언트와 브로커 간 연결을 유지하며 브로커를 통해 메시지를 실시간으로 전달한다. 
HTTP: 일반적으로 요청-응답 패턴을 따른다. 클라이언트가 요청을 보낼 때만 서버와 통신한다. 따라서 실시간 통신에는 적합하지 않다. 

* 사용 사례:
MQTT: IoT 및 M2M 통신에 적합하다. 작은 디바이스 간의 경량하고 효율적인 통신을 지원하며, 대량의 센서 데이터를 실시간으로 전송할 수 있다. 
HTTP: 웹 브라우저와 서버 간의 통신에 주로 사용된다. 웹 페이지의 로딩, 폼 제출, API 호출 등에 사용된다. 

# 2. 실습
## 2.1. 초음파 센서 거리 측정

### 초음파 센서
> 음파 파동을 사용하여 거리를 측정하는 센서이다. 

![스크린샷 2024-05-08 144732](https://github.com/sookite22/SmartDivice_24/assets/162407612/ce7eda20-b89a-4248-b96f-ee14d59f2a95)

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
-------------------------------------------------------------
## 2.2. 초음파 센서값 Publish
### 라이브러리 설치
* __'PubSubClient by Nick O’Leary'__ 를 검색하고 설치한다. 

![스크린샷 2024-05-08 142944](https://github.com/sookite22/SmartDivice_24/assets/162407612/189f771f-dd8f-4cb3-a18b-549b243863d8)

### 코드 작성
```cpp
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```

### 결과 확인
* __MQTT dashboard__ 앱을 설치한다. 

-----------------------------------------------------------------
## 2.3. 능동 부저 제어
### 능동 부저
> 전기 신호를 가지고 직접 소리를 발생시키는 부저이다. 

![스크린샷 2024-05-13 153948](https://github.com/sookite22/SmartDivice_24/assets/162407612/17160f78-0239-408f-98b1-2dee72e40a33)

### 회로 연결
![스크린샷 2024-05-13 154021](https://github.com/sookite22/SmartDivice_24/assets/162407612/b61ebdcb-ee7f-4b9d-b2ba-8db95eaec859)

### 코드 작성
```cpp
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

### 결과 확인
* 능동 부저는 자체적으로 진동체를 가지고 있어 전원만 넣어 주면 소리가 난다. 

https://github.com/sookite22/SmartDivice_24/assets/162407612/f67751a8-9738-4b5e-92bc-0f6d13558e53

---------------------------------------------------------------
## 2.4. 능동 부저 Subcriber
### 코드 작성
```cpp
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "여기에_당신의_SSID_입력";
const char* password = "여기에_당신의_비밀번호_입력";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

### '부저' 대시 보드 생성


### 결과 확인

# 후기
 