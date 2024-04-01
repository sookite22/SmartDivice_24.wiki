# 목차
* 블루투스
  * 블루투스란?
  * 클래식 블루투스(Bluetooth)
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

(클래식/BLE 차이 사진 첨부)
* 블루투스 통신에는 두 가지의 주요 방식이 존재한다. 

## 1.2. 클래식 블루투스

## 1.3. BLE


# 2. 실습
## 2.1. 클래식 블루투스 방식
### 2.1.1. 블루투스 클래식 방식으로 스마트폰과 통신
#### 코드 작성
* _File > Examples > BluetoothSerial > SerialToSerialBT_
![스크린샷 2024-04-01 230030](https://github.com/sookite22/SmartDivice_24/assets/162407612/178d71a2-a837-487b-bd6d-b643f8eee56b)

![스크린샷 2024-03-27 161308](https://github.com/sookite22/SmartDivice_24/assets/162407612/fc505255-153f-45da-b53d-02253584e2b5)

#### 결과 확인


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

#### 결과 확인
![KakaoTalk_20240401_164442950](https://github.com/sookite22/SmartDivice_24/assets/162407612/ad4aaedf-c6ef-4773-b5ef-86a5192868e7)

### 2.2.2. BLE 통신으로 RGB 제어


# 후기
블루투스는 헤드셋에서 시작된 기술이기도 하다. 