# 목차
* JSON 라이브러리
* 인코딩과 디코딩
  * 인코딩
  * 디코딩
* 실습 
  * JSON 디코딩
  * JSON 인코딩
* 후기


# 1. 
네트워크 전송 시 사용하는 JSON 데이터의 길이가 길어지거나, 사용할 키 값의 종류가 많아지면 코드가 복잡해지고 가독성이 떨어진다. 이런 경우 ArduinoJson 라이브러리를 활용하면 좋다. 

# 2. 

# 3. 실습
## 3.1. JSON 디코딩
챕터 11의 코드 중, Access token을 요청하는 코드를 Json Library를 활용하도록 수정해 보자. 

### "Arduinojson by Benoit Blanchon" 설치
아마 이전 실습에서 이미 설치를 했을 것이다. 

![스크린샷 2024-06-19 121619](https://github.com/sookite22/SmartDivice_24/assets/162407612/26e83236-ecc4-4d1d-bdb4-494d98b31a76)

### 버퍼 사이즈 계산 Step1: 
https://arduinojson.org/v6/assistant/#/ 이동하여 다음과 같이 Processor와 Mode, Input type 설정을 진행한다. 

![스크린샷 2024-06-19 122044](https://github.com/sookite22/SmartDivice_24/assets/162407612/5a66b5e4-f6fe-4a8f-a825-bce29c13d18d)

### 버퍼 사이즈 계산 Step2:
샘플 JSON 데이터를 입력한다. 

![스크린샷 2024-06-19 123036](https://github.com/sookite22/SmartDivice_24/assets/162407612/e04f2446-5361-4e9e-85c3-4ded934b6a6b)

### 버퍼 사이즈 계산 Step3:
권장 버퍼 크기를 확인한다. 

![스크린샷 2024-06-19 123129](https://github.com/sookite22/SmartDivice_24/assets/162407612/4b17d2f6-9025-4910-a27f-4a2d0bc5fea9)

### 코드 작성
```cpp
#include <ArduinoJson.h>
void setup() {
  // Initialize serial port
  Serial.begin(115200);
  while (!Serial) continue;
  delay(3000);
  // JSON 문서 할당
  //
  // 괄호 안의 200은 메모리 풀의 용량(바이트)입니다.
  // JSON 문서와 일치하도록 이 값을 변경하는 것을 잊지 마십시오.
  // https://arduinojson.org/v6/assistant 를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;
  // StaticJsonDocument<N>은 스택에 메모리를 할당합니다.
  // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
  // DynamicJsonDocument doc(200);
  // JSON 입력 문자열.
  char json[] = R"rawliteral({
    "token_type":"bearer",
    "access_token":"c281d73b097",
    "expires_in":43199,
    "refresh_token":"0a0c90af08f",
    "refresh_token_expires_in":5184000,
    "scope":"account_email profile"
  })rawliteral";
  Serial.println(json);
  // Deserialize the JSON document
  DeserializationError error = deserializeJson(doc, json);
  // Test if parsing succeeds.
  if (error) {
    Serial.print(F("deserializeJson() failed: "));
    Serial.println(error.f_str());
    return;
  }
  // Fetch values.
  const char* access_token = doc["access_token"];
  const char* refresh_token = doc["refresh_token"];
  long expires_in = doc["expires_in"];
  // Print values.
  Serial.print("Access token : ");
  Serial.println(access_token);
  Serial.print("Refresh token : ");
  Serial.println(refresh_token);
  Serial.print("Expire time : ");
  Serial.println(expires_in);
}
void loop() {
  // not used in this example
}
```

이는 ArdoinoJson 라이브러리를 사용하여 JSON 문자열을 파싱하고, 특정 값을 추출한 후, 시리얼 모니터에 출력하는 프로그램이다. 

### 결과 확인
![스크린샷 2024-06-19 124526](https://github.com/sookite22/SmartDivice_24/assets/162407612/d9de0c3a-c2a9-476c-bab5-b1933a98efa9)

JSON 문자열의 데이터를 파싱하여 각각의 값으로 출력된 것을 확인할 수 있다. 



## 3.2. JSON 인코딩