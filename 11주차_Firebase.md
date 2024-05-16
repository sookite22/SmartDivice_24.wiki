# 목차
* Firebase
* 실습
  * Firebase 프로젝트 만들기
  * 빛 감지 센서값 읽기
  * 빛 감지 센서값 데이터 로깅
  * (그래프화)
* 후기

# Firebase란?
* IOT 시스템에서 데이터베이스를 사용시 장점
1. 데이터 저장: 데이터베이스를 사용하여 장치에서 생성된 데이터를 저장. 데이터를 장기적으로 보존하고 분석, 추세 식별 및 장치 성능 모니터링에 활용.
2. 데이터 공유: 데이터베이스를 사용하여 장치 간에 데이터를 공유하여 장치간 상호 작용 및 정보를 공유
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


## 2. 빛 감지 센서값 읽기
* // cds 설명 추가

## 3. 빛 감지 센서값 데이터 로깅

## 4. 위 센서값을 그래프 등으로 표현(대시보드)




# 후기
 