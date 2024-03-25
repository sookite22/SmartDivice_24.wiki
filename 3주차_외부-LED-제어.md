# 목차
* ESP32 실습 키트
  * 구성품
  * ESP32 Devkit 핀
* ESP32 GPIO 다루기
* 실습 - 외부 LED 제어
  * 점멸
  * 밝기 변화
  * 버튼 모듈로 ON/OFF 조작
  * 가변저항 모듈로 밝기 제어
    * map 함수
    * 가변저항 - 해상도의 이해
    * 옴의 법칙
* 후기

# 1. ESP32 실습 키트
## 1.1. 구성품
> ESP32, ESP32 확장 실드, 점퍼 케이블, LED 모듈, RGB LED 모듈, 버튼 모듈, 가변 저항 모듈, 온습도 센서 모듈, OLED, 빛 센서 모듈, 엑티브 부저 모듈, 초음파 센서, 토양 습도 센서 모듈, USB 5핀 케이블. 

## 1.2. ESP32 Devkit 핀

![스크린샷 2024-03-25 173514](https://github.com/sookite22/SmartDivice_24/assets/162407612/29a80b27-c78a-4876-abca-778f1d136b62)

* EN, VIN, 3V3, GND핀 및 입력 전용핀(34(EN), 35, 36, 39)을 제외한 모든 핀을 디지털 출력으로 사용 가능하다. 

# 실습 - 외부 LED 제어
## 1) 점멸
### 보드 연결
![스크린샷 2024-03-25 181705](https://github.com/sookite22/SmartDivice_24/assets/162407612/755de3fa-a53a-4400-932d-a4e06d1b9aca)

### 코드 입력
![스크린샷 2024-03-25 175824](https://github.com/sookite22/SmartDivice_24/assets/162407612/5e910b90-f8e6-43d3-b746-cf2769521ff3)

### 결과
https://github.com/sookite22/SmartDivice_24/assets/162407612/2d0da442-d629-47fa-83d6-2ad8bd7fdfb5

--------------------------------------
## 2) 밝기 변화
### 보드 연결
![스크린샷 2024-03-25 181705](https://github.com/sookite22/SmartDivice_24/assets/162407612/755de3fa-a53a-4400-932d-a4e06d1b9aca)

### 코드 입력
![스크린샷 2024-03-25 175922](https://github.com/sookite22/SmartDivice_24/assets/162407612/8dc0f4a3-4dff-44d4-9636-a2dd8be47e2d)

### 결과
https://github.com/sookite22/SmartDivice_24/assets/162407612/04556d7b-001e-49b3-84ed-ed9aae435fac

--------------------------------------
## 3) 버튼 모듈로 ON/OFF 조작
### 보드 연결
![스크린샷 2024-03-25 181832](https://github.com/sookite22/SmartDivice_24/assets/162407612/2abd9121-e0aa-4107-aa0d-a33d699381ab)

### 코드 입력
![스크린샷 2024-03-25 180550](https://github.com/sookite22/SmartDivice_24/assets/162407612/824ab430-97ea-4310-8dd1-a8ed83b2e748)

### 결과
https://github.com/sookite22/SmartDivice_24/assets/162407612/93066a70-d2a9-4973-8e83-1f4b5a7e9109

--------------------------------------
## 4) 가변저항 모듈로 밝기 제어
### 보드 연결
![스크린샷 2024-03-25 182137](https://github.com/sookite22/SmartDivice_24/assets/162407612/ba2d4acd-e7d2-41ed-b48e-2cd9d23e0752)

### 코드 입력
![스크린샷 2024-03-25 181137](https://github.com/sookite22/SmartDivice_24/assets/162407612/ec377753-0c50-4ad6-9877-1c526183d8f0)

* 아날로그 입력은 0~4095 값을 리턴한다. 
* 그러므로 potPin 변수는 0~4095 값을 가지게 된다. 

### 결과
https://github.com/sookite22/SmartDivice_24/assets/162407612/8787f405-e32d-41ad-a4c9-542d3ef909cb

## 4-1) map 함수란?
> map 함수는 주어진 범위에서의 값을 다른 범위로 변환하는 데 사용된다. 
> > map(변환하려는 값, 현재 값의 최소 범위, 현재 값의 최대 범위, 목표 값의 최소 범위, 목표 값의 최대 범위);
* 위 코드에서 analogRead(potPin)은 가변 저항 모듈에서 읽은 값을 반환한다. 
* analogWrite(ledPin, map(potValue, 0, 4095, 0, 255))는 potValue 값을 0부터 4095까지의 범위에서 0부터 255까지의 범위로 변환하여 LED 밝기를 조절한다. 

## 4-2) 가변저항 - 해상도의 이해

## 4-3) 옴의 법칙
> 옴의 법칙은 전기 회로에서 전압, 전류 및 저항 간의 관계를 설명하는 기본 법칙 중 하나이다. 
> > _V = I * R_

![image](https://github.com/sookite22/SmartDivice_24/assets/162407612/ff4c6895-196d-4b20-a24e-4854047ec30d)

* 전압(Voltage)은 전기 회로에서 전력을 나타낸다. 단위 - 볼트(V)
* 전류(Current)는 전기 회로를 통해 흐르는 전자의 흐름을 나타낸다. 단위 - 암페어(Ampere, A)
* 저항(Resistance)은 전기 회로에서 전류의 흐름을 제한하는 속성을 나타낸다. 단위 - 옴(Ohm, Ω)

![image](https://github.com/sookite22/SmartDivice_24/assets/162407612/82f1acee-2e40-4df0-9ed2-fd14d7f22057)

* 이 법칙은 전기 회로의 각 구성 요소의 상호 작용을 설명한다. 즉, 전압은 전류와 저항의 곱으로 정의된다. 따라서 전압은 전류와 저항에 의해 결정된다. 예를 들어, 저항이 크면 전류가 작아지고, 전압도 작아진다. 

# 후기
