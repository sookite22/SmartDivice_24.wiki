# 목차
* Firebase
* 실습
  * Firebase 프로젝트 만들기
  * 빛 감지 센서값 읽기
    * 빛 감지 센서(조도 센서)
  * 빛 감지 센서값 데이터 로깅
  * (그래프화)
* 후기

# Firebase란?
* IoT 시스템에서 데이터베이스를 사용 시 장점
1. 데이터 저장: 데이터베이스를 사용하여 장치에서 생성된 데이터를 저장. 데이터를 장기적으로 보존하고 분석, 추세 식별 및 장치 성능 모니터링에 활용.
2. 데이터 공유: 데이터베이스를 사용하여 장치 간에 데이터를 공유하여 장치 간 상호 작용 및 정보를 공유
3. 데이터 분석: 생성된 데이터를 분석을 통해 추세를 파악하고 분석 결과를 바탕으로 장치 성능을 개선.
4. 데이터 보안: 데이터베이스는 무단 액세스, 사용, 공개, 중단, 수정 또는 파괴로부터 데이터를 보호.
5. 데이터 백업: 데이터 손실로부터 데이터를 보호하고, 중요한 정보를 복구할 수 있는 안정성을 제공

# 실습
* Firebase와 데이터베이스로 인증 기능 위주로 실습을 할 것이다. 이는 크게 4가지로 구성된다. 
![스크린샷 2024-05-16 095628(1)](https://github.com/sookite22/SmartDivice_24/assets/162407612/ebfd264e-1048-4b85-94de-903bdb9d519e)

## 1. Firebase 프로젝트 만들기(LED 제어)
대표적인 데이터 베이스인 Firebase에 ESP32의 센서값을 저장하는 프로젝트를 해보자. 

### 1단계 - Firebase 프로젝트 생
1. "Firebase 콘솔(https://console.firebase.google.com)" 에 구글 아이디로 로그인한다. 

2. 로그인 첫 화면에서 "프로젝트 만들기"를 선택한다. 
![스크린샷 2024-05-16 103344](https://github.com/sookite22/SmartDivice_24/assets/162407612/1eef0ce3-7ad1-4385-88b9-c4a4d8aaf284)

3. 프로젝트 이름을 입력한 후, 다음과 같이 계속 진행한다. 
![스크린샷 2024-05-16 103602](https://github.com/sookite22/SmartDivice_24/assets/162407612/0c6d6d37-cfb1-4107-80c4-00109918be48)
![스크린샷 2024-05-16 103858](https://github.com/sookite22/SmartDivice_24/assets/162407612/df1b8c36-5c55-4442-9d62-7f2f2dfff595)

### 2단계 - Realtime Database 설정
1. 빌드 > Realtime Database" 섹션으로 이동 후, "데이터베이스 만들기"를 클릭한다. 

![스크린샷 2024-05-16 104139](https://github.com/sookite22/SmartDivice_24/assets/162407612/e7562d09-bdf5-48f0-a9c8-989b2599e8ea)

2. "데이터베이스 만들기"를 클릭한 후, 데이터베이스 서버의 위치를 설정하고 테스트 모드로 사용 설정해 준다. 

![스크린샷 2024-05-16 105031](https://github.com/sookite22/SmartDivice_24/assets/162407612/882ec8c2-e6ef-4b68-948a-d723eac2aa31)
![스크린샷 2024-05-16 105110](https://github.com/sookite22/SmartDivice_24/assets/162407612/e21e4cc6-f1a4-4705-ad68-3bf422ec8973)

3. 데이터베이스의 URL을 확인하고 복사해 둔다. Database의 읽기, 쓰기 규칙을 설정해 준다. 

![스크린샷 2024-05-16 105355](https://github.com/sookite22/SmartDivice_24/assets/162407612/86e41b09-15d7-4743-9cb5-7c16582ee30e)
![스크린샷 2024-05-16 105745](https://github.com/sookite22/SmartDivice_24/assets/162407612/32f620ed-e6bf-4d5e-8100-013f1a3b26d4)

### 3단계 - Firebase 인증 등록
1. Firebase 콘솔의 “빌드 → Authentication” 섹션으로 이동하여 '시작하기'를 클릭한다. 

![스크린샷 2024-05-16 110023](https://github.com/sookite22/SmartDivice_24/assets/162407612/f8d65c7b-906c-4ea7-b1c7-fc7522e3af7f)

2. 익명(Anonymous) 방식을 선택한 후, 사용 설정 ON

![스크린샷 2024-05-16 110145](https://github.com/sookite22/SmartDivice_24/assets/162407612/ca3ccf98-0b45-4a4f-b8e2-2623fb9160fb)
![스크린샷 2024-05-16 110225](https://github.com/sookite22/SmartDivice_24/assets/162407612/97a6a717-f4a7-4315-b209-718fc7e4d9f7)

### 4단계 - WEB API KEY 받기
1. “프로젝트 설정”으로 이동한다. 탭에서 웹 API키를 확인하고 복사해 둔다. 

![스크린샷 2024-05-16 110348](https://github.com/sookite22/SmartDivice_24/assets/162407612/2c58a666-d477-41df-8272-7356ba90ef32)
![스크린샷 2024-05-16 110432](https://github.com/sookite22/SmartDivice_24/assets/162407612/af7e299b-3d24-455c-ae9c-19db0685de15)

### 5단계 - 라이브러리 설치
1. _“Firebase ESP32 Client by Mobizt”_ 를 검색하고 설치한다. 

![스크린샷 2024-05-16 111004](https://github.com/sookite22/SmartDivice_24/assets/162407612/0c82d596-eb56-4eb6-8d8a-2d6377cd450c)
* 가장 최신 버전에서는 에러가 발생하므로 위와 동일한 4.3.10 버전으로 다운로드한다. 

### 코드 작성
```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

### 결과 확인
* Firebase의 ledState값에 따라 ESP32의 내장 LED가 켜지거나 꺼짐을 확인할 수 있다. 

## 2. 빛 감지 센서값 읽기
### __빛 감지 센서(조도 센서)__ 란?

![스크린샷 2024-05-16 113235](https://github.com/sookite22/SmartDivice_24/assets/162407612/5238b2e0-a06e-45ad-846f-0593159d45d2)

> 조도 센서(황화카드뮴(Cds)셀)는 측정된 빛의 세기에 따라 _저항값_ 이 변하는 센서이다. 
>> ESP32에서는 이 저항값을 읽을 수 없다. 그러므로 본 실습에서는 저항값을 전압(아날로그값 0V~5V)으로 변환해주는 회로가 필요하다. 그러나 ESP32에서 아날로그값을 읽을 수 없기 때문에 이를 디지털값으로 변환(ADC 내장 모듈 이용)해준다. 

* 옴의 법칙

* Cds

### 회로 연결

![스크린샷 2024-05-16 113318](https://github.com/sookite22/SmartDivice_24/assets/162407612/63099b5a-b00b-406c-9693-10779d5861f7)

### 코드 작성
```cpp
int sensorPin = 34; // 34번 핀은 ADC를 지원하는 핀이다. 
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

### 결과 확인
![스크린샷 2024-05-16 114953](https://github.com/sookite22/SmartDivice_24/assets/162407612/91c1feb4-aea7-46f9-969a-3316877b15c7)

* 시리얼 모니터를 통해 빛 감지 센서를 가리면 값이 감소하고 빛을 비추면 값이 증가하는 것을 확인할 수 있다. 

## 3. 빛 감지 센서값 데이터 로깅


## 4. 위 센서값을 그래프 등으로 표현(대시보드)



# 후기
 