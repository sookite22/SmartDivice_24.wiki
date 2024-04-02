# 목차
* 블루투스(Bluetooth)
  * 블루투스란?
  * 클래식 블루투스
  * BLE(Bluetooth Low Energy)
* 실습
  * 클래식 블루투스 방식
    * 블루투스 클래식 방식으로 스마트폰과 통신
  * BLE 방식
    * RGB 모듈 제어
    * BLE 통신으로 RGB 제어
* 후기

# 1. 블루투스(Bluetooth)
## 1.1. 블루투스란?
> 블루투스는 __무선 통신 기술__ 중 하나로, 짧은 거리에서 데이터를 주고받을 수 있게 해주는 기술을 말한다. 블루투스는 주파수 허브 기술을 기반으로 하며, _전자기파_ 를 이용하여 데이터를 전송한다. 블루투스 장치는 대부분 2.4GHz 주파수 대역을 사용하며, 일반적으로 10m 정도의 짧은 거리에서 작동한다. 무선으로 페어링된 장치들 간에 데이터를 안정적으로 전송하거나 연결 가능하게 하며, 전력 소비가 비교적 낮아 휴대용 장치에서도 많이 사용된다. 주로 휴대전화, 스마트폰, 노트북, 태블릿, 헤드셋, 스피커, 마우스, 키보드 등과 같은 다양한 전자 기기들 간에 데이터를 전송하거나 연결하는 데 사용된다. 

* 블루투스 통신에는 두 가지의 주요 방식이 존재한다. 
![스크린샷 2024-04-02 121122](https://github.com/sookite22/SmartDivice_24/assets/162407612/60ff0a92-f3ee-4cfe-9dca-2910b23dfa78)

## 1.2. 클래식 블루투스


## 1.3. BLE(Bluetooth Low Energy)


# 2. 실습
## 2.1. 클래식 블루투스 방식
### 2.1.1. 블루투스 클래식 방식으로 스마트폰과 통신
#### 코드 작성
* _File > Examples > BluetoothSerial > SerialToSerialBT_

![스크린샷 2024-04-01 230030](https://github.com/sookite22/SmartDivice_24/assets/162407612/178d71a2-a837-487b-bd6d-b643f8eee56b)

![스크린샷 2024-03-27 161308](https://github.com/sookite22/SmartDivice_24/assets/162407612/fc505255-153f-45da-b53d-02253584e2b5)
----------------------------------------------------------------
#### 스마트폰과 연결
##### 1단계
* __Serial Bluetooth Terminal__ 앱을 설치한다. 

![KakaoTalk_20240401_231408886_02](https://github.com/sookite22/SmartDivice_24/assets/162407612/4327f254-2d2b-430c-bbe1-a0dc73302b5c)
##### 2단계 
* 자신이 설정한 이름의 디바이스를 블루투스로 연결한다. 
![KakaoTalk_20240401_230803395](https://github.com/sookite22/SmartDivice_24/assets/162407612/7f0088a8-8819-4e13-927a-65d58c91d6a9)

##### 3단계 
* 설치한 앱에서 찾아 연결한다. 
![KakaoTalk_20240401_231408886](https://github.com/sookite22/SmartDivice_24/assets/162407612/d38edf56-06cc-4cfc-a2ff-1f88fe9b0d7a)

##### 4단계
* 클릭 후 메세지를 입력하여 통신한다. 
![KakaoTalk_20240401_231408886_01](https://github.com/sookite22/SmartDivice_24/assets/162407612/79fa2b46-4e7d-4958-a7ef-fe4859f2759c)
------------------------------------------------------------------
#### 결과 확인
* _Tools > Serial Monitor_

![스크린샷 2024-04-01 230433](https://github.com/sookite22/SmartDivice_24/assets/162407612/6bfcbd1b-008f-4944-bc43-2a9c8ecdc290)
* 시리얼 모니터를 통해 통신 결과를 확인할 수 있다. 

![스크린샷 2024-04-01 231125](https://github.com/sookite22/SmartDivice_24/assets/162407612/b642b4cd-2218-41a0-93b0-b487adc8b14b)
* 그러나 시리얼 모니터에 출력값이 깨지는 오류가 나타났다. 

#### 오류 해결
* 시리얼 통신 설정을 다시 확인해보았다. 시리얼 모니터와 ESP32 간 시리얼 통신 속도가 일치하지 않는 경우 데이터가 손실되거나 왜곡될 수 있기 때문이다. 

![스크린샷 2024-04-01 232902](https://github.com/sookite22/SmartDivice_24/assets/162407612/a815a652-1515-41b0-b5b7-edb11861fccb)
* 왼쪽 하단 시리얼 통신 속도를 115200baud로 바꿔주었다. 

![스크린샷 2024-04-01 233152](https://github.com/sookite22/SmartDivice_24/assets/162407612/db7d3f20-64d2-446b-ac63-4fa3e3830c4e)
* 출력에 성공하였다. 

----------------------------------------------------------
## 2.2. BLE 방식
### 2.2.1. RGB 모듈 제어
#### 보드 연결
![스크린샷 2024-03-27 160032](https://github.com/sookite22/SmartDivice_24/assets/162407612/2e539527-576c-44c3-885c-26f218bf3f35)

#### 코드 작성
![스크린샷 2024-03-27 161013](https://github.com/sookite22/SmartDivice_24/assets/162407612/737d7eed-8835-4a8f-8618-e659066cfb5c)
> Red LED - analogWrite(RED_PIN, 0); 으로 설정
>> Green LED - analogWrite(GREEN_PIN, 0); 으로 설정
>>> Blue LED - analogWrite(BLUE_PIN, 0); 으로 설정
>>>> White LED - 모든 핀을 0으로 설정
* 각 색상 핀을 0으로 설정하면 해당 색상이 켜지고, 255로 설정하면 해당 색상이 꺼진다. 즉 캐소드 타입의 LED와 반대로 PWM값을 설정하여 제어해야 한다. 

#### 결과 확인
![KakaoTalk_20240401_164442950](https://github.com/sookite22/SmartDivice_24/assets/162407612/ad4aaedf-c6ef-4773-b5ef-86a5192868e7)

### 2.2.2. BLE 통신으로 RGB 제어
#### 코드 작성
* UUID(Universally Unique Identifier): 고유한 식별자를 나타낸다. https://www.uuidgenerator.net/ 에서 새로운 UUID를 생성하여 사용한다. 
![스크린샷 2024-04-02 003124](https://github.com/sookite22/SmartDivice_24/assets/162407612/8af63e39-e2e9-487b-b08c-1b0266588a21)


* 헤더 파일과 핀 번호를 추가로 정의해주었다. 
![스크린샷 2024-04-02 010713](https://github.com/sookite22/SmartDivice_24/assets/162407612/311e416f-83ce-42fe-9760-76627dc242d2)
![스크린샷 2024-04-02 010744](https://github.com/sookite22/SmartDivice_24/assets/162407612/9ff36076-3827-414d-933a-464024e23b36)
![스크린샷 2024-04-02 010824](https://github.com/sookite22/SmartDivice_24/assets/162407612/5807ac98-d1d6-41cb-b4be-51635396a252)

#### 스마트폰과 연결
* __nRF Connect for Mobile__ 앱을 설치한다. 
![KakaoTalk_20240401_234601061](https://github.com/sookite22/SmartDivice_24/assets/162407612/97ce3edc-bed8-4e25-9a1f-4984705889e0)

* 앱에서 RGB LED Control을 연결한다. 
![KakaoTalk_20240402_003801903](https://github.com/sookite22/SmartDivice_24/assets/162407612/efed6b57-0a06-4f07-95a5-bcdbeb8b10d5)
![KakaoTalk_20240402_003801903_01](https://github.com/sookite22/SmartDivice_24/assets/162407612/8d101f48-d65f-4d8b-933b-9953b5959650)
![KakaoTalk_20240402_003801903_05](https://github.com/sookite22/SmartDivice_24/assets/162407612/f921fa7e-91a7-4db9-8dcc-fd8d53a23d86)
![KakaoTalk_20240402_003801903_04](https://github.com/sookite22/SmartDivice_24/assets/162407612/f630d681-b997-4f0e-8e2b-c197a8a1d154)

#### 결과 확인
![KakaoTalk_20240402_005738052](https://github.com/sookite22/SmartDivice_24/assets/162407612/c19a9acf-ad09-437f-8ad5-1a09218af16b)
* 빨간색 불빛을 확인할 수 있다. 

# 후기
블루투스는 헤드셋에서 시작된 기술이기도 하다. 