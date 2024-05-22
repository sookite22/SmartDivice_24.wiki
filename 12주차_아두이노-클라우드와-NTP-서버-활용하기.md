# 목차
* 아두이노 클라우드
* 실습
  * 아두이노 IOT 클라우드 활용
  * 

# 아두이노 클라우드란?

# 실습
## 아두이노 IOT 클라우드 활용 - 온도, 습도 데이터를 모니터링하고 LED 제어하기 - OLED 디스플레이에 문자 출력
### 하드웨어 준비
* 준비물 : ESP32, ESP32 확장 실드, DH11 온습도 센서, LED 모듈

### 회로 연결
![KakaoTalk_20240522_150657694](https://github.com/sookite22/SmartDivice_24/assets/162407612/8e2266de-da12-4db9-90ea-9917104b71e7)

### 아두이노 클라우드 설정
1. _https://cloud.arduino.cc/_ 에 Sign In 한 후, 오른쪽 상단 메뉴를 통해 Arduino Cloud 사이트로 이동한다. 

![스크린샷 2024-05-22 143933](https://github.com/sookite22/SmartDivice_24/assets/162407612/d2dd1558-9824-4e64-8bcd-cf3c1998ac54)
![스크린샷 2024-05-22 144259](https://github.com/sookite22/SmartDivice_24/assets/162407612/941aff29-83b2-41fc-a963-1b7085435033)

2. Thing tab에서 “CREATE THING” 버튼을 클릭한다. 

![스크린샷 2024-05-22 144501](https://github.com/sookite22/SmartDivice_24/assets/162407612/c4f1d728-7033-4828-bd51-e4d505f2f04e)

3. 프로젝트의 이름을 입력하고 “ADD VARIABLE” 버튼을 클릭한다. 

![스크린샷 2024-05-22 144648](https://github.com/sookite22/SmartDivice_24/assets/162407612/9bcd2703-0bfd-49bd-a65c-c14d3538f76b)

4. LED 상태를 제어하기 위한 led_state 변수를 추가한다. 

![스크린샷 2024-05-22 144907](https://github.com/sookite22/SmartDivice_24/assets/162407612/1c0e7a1d-4768-4ec7-8a62-6533136ff8c2)

5. LED 상태를 제어하기 위한 led_state 변수를 추가한다. 

![스크린샷 2024-05-22 145109](https://github.com/sookite22/SmartDivice_24/assets/162407612/3208ec61-e2b2-4324-aaab-c445a8512770)

### 장치 설정
1. “Associated Device” 섹션에서 “Select Device” 버튼을 클릭한다.

![스크린샷 2024-05-22 145221](https://github.com/sookite22/SmartDivice_24/assets/162407612/8c1970a8-e78a-4206-b838-5650a106bb6d)

2. “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭한다. 

![스크린샷 2024-05-22 145314](https://github.com/sookite22/SmartDivice_24/assets/162407612/e9d5d061-46de-4399-91d2-7c77a31a62ba)

3. ESP32를 선택하고 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택한 후, Device의 이름을 정하고 다음으로 진행한다. 

![스크린샷 2024-05-22 145428](https://github.com/sookite22/SmartDivice_24/assets/162407612/5d0de9e8-8726-4e8c-98ff-63fffd761786)

4. “Device ID”와 “Security Key”를 받게 된다. “Security Key”는 이 화면에서만 조회할 수 있으므로 반드시 메모해두어야 한다. 

![스크린샷 2024-05-22 145805(1)](https://github.com/sookite22/SmartDivice_24/assets/162407612/3077e864-568f-4196-b489-33063bfaa33b)

### 네트워크 설정
1. Network” 섹션에서 “Configure”버튼을 클릭한다. 

![스크린샷 2024-05-22 150301](https://github.com/sookite22/SmartDivice_24/assets/162407612/792bf249-5f13-4120-87a1-e256811adab6)

2. 네트워크 이름, 네트워크 암호 및 “Security Key”를 입력한 후, 완료되면 “저장”을 클릭한다. 

![스크린샷 2024-05-22 151821](https://github.com/sookite22/SmartDivice_24/assets/162407612/49cc851d-b777-4554-bd92-fc74f5ff4f0c)

### 보드 프로그래밍
* “Sketch” 탭에서는 자동으로 생성된 스케치 파일을 볼 수 있다. 

![스크린샷 2024-05-22 152151](https://github.com/sookite22/SmartDivice_24/assets/162407612/d445afa6-2b34-4393-a0a2-515fbf5bd9a5)

> 일반적인 “.ino” 파일과 구조가 같다. 그러나 네트워크 및 클라우드에 연결하기 위한 몇 가지 추가 코드가 존재한다. 예를 들어, 읽기 권한을 가진 클라우드 변수를 사용하여 저장하는 코드이다. 스케치가 업로드되면 일반 스케치로 작동하지만 동시에 클라우드 변수도 업데이트된다. 또한, 읽기 및 쓰기 권한이 활성화된 변수를 생성하면 스케치 파일 하단에 함수도 생성된다. 이는 이 변수가 변경될 때마다 실행되는 함수이다. 계속 실행돼야 하는 코드는 기존 아두이노 코드와 같이 loop() 함수에 작성하면 된다. 

### 코드 작성
```cpp
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}
```

### 스케치 업로드
프로그램을 보드에 업로드하려면 “업로드” 버튼을 클릭한다. 

USB 포트를 통해 스케치를 업로드하려면 Create Agent가 필요하다. 
스케치 탭에 진입했을 때 아래 메시지 창이 뜬다면 Create Agent가 설치되어 있지 않은 것이다. 

![스크린샷 2024-05-22 165419](https://github.com/sookite22/SmartDivice_24/assets/162407612/84430673-e2e7-4b7e-aa95-d8d77db1848d)

“Learn More”를 누르면 download 링크를 확인할 수 있다. 

![스크린샷 2024-05-22 165534](https://github.com/sookite22/SmartDivice_24/assets/162407612/fefcc6a9-4424-4744-891c-312aae86377d)

Create Agent를 다운 받는다. 

그러면 실행이 되는 것을 확인할 수 있다. 

![스크린샷 2024-05-22 170139](https://github.com/sookite22/SmartDivice_24/assets/162407612/061a420f-1cb8-4eff-a8c4-84dfabc6af94)

### 대시 보드 설정
> 대시 보드는 클라우드를 통해 보드와 상호작용하기 위한 시각적 사용자 인터페이스다. 이는 IoT 프로젝트에 요구 사항 따라 다양한 설정을 할 수 있다. 

Arduino Cloud 홈 페이지에서 “Dashboard” 메뉴를 클릭하여 대시 보드에 액세스할 수 있다. 

![스크린샷 2024-05-22 170337](https://github.com/sookite22/SmartDivice_24/assets/162407612/c0c750ae-11f2-4816-a1b7-e8d63285724f)

### 위젯 추가
> 위젯은 우리가 만드는 변수의 시각적 표현이다. 

위젯을 만들어 보자.

![스크린샷 2024-05-22 170614](https://github.com/sookite22/SmartDivice_24/assets/162407612/a4ae7e27-162e-44e9-a91b-7a8832158777)

led_state 변수를 제어할 switch 위젯을 선택한다. 위젯의 이름을 정한 후,  “Link Variable” 버튼을 클릭하 디바이스(ESP32)와 변수(led_state)를 선택하여 위젯에 연결한다. 
![스크린샷 2024-05-22 170755](https://github.com/sookite22/SmartDivice_24/assets/162407612/dfefeda5-8e01-4129-9f82-d7a26f4153a3)
![스크린샷 2024-05-22 170909](https://github.com/sookite22/SmartDivice_24/assets/162407612/f479dca9-3932-4b0a-824f-a0c93a5b6769)

temperature를 모니터링할 Chart 위젯을 추가한다.  

![스크린샷 2024-05-22 171038](https://github.com/sookite22/SmartDivice_24/assets/162407612/d1abf1b9-6965-4414-9b91-6c2c4f7d509c)

디바이스(ESP32)와 변수(temperature)를 선택하여 연결한다. 

![스크린샷 2024-05-22 171124](https://github.com/sookite22/SmartDivice_24/assets/162407612/b12538b5-a0ba-4d3f-8ce7-168d2c6cbf8c)
![스크린샷 2024-05-22 171200](https://github.com/sookite22/SmartDivice_24/assets/162407612/e993b732-5f44-4d80-9e54-a58571a4b628)

* 위젯 크기를 수정하거나 스마트폰 어플의 화면도 편집 가능하다. 
![스크린샷 2024-05-22 171507](https://github.com/sookite22/SmartDivice_24/assets/162407612/878dab28-d368-49e9-b62e-d1446735b762)

### 결과 확인

위젯을 연결하면 실시간으로 온도 값이 업데이트되는 것을 확인할 수 있다. 







