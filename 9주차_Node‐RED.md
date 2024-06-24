# 목차
* Node-RED
* 실습
  * Node-RED 설치

# Node-RED란?
> 시각적 프로그래밍을 통해 IoT, 웹 서비스, 데이터베이스 등의 다양한 시스템을 연결하고 자동화할 수 있는 플로우 기반의 프로그래밍 도구이다. IBM에 의해 개발되었고, 오픈 소스 프로젝트로 유지 관리되고 있다. 

# 실습
## Node-RED 설치 
1. Node-RED를 설치하기 위해서는 먼저 https://nodejs.org/en 에서 __Node.js__ 를 다운 받고 설치해야 한다. 

![스크린샷 2024-06-24 161159](https://github.com/sookite22/SmartDivice_24/assets/162407612/e2aabb62-0696-4cc5-876a-b7b8708c6ef4)

2. 프롬포트 창에 다음과 같이 입력하여 Node-RED를 설치한다.

```bash
node -v // node.js 버전 확인
npm install -g --unsafe-perm node-red // node-red 설치
npm install node-red-dashboard // 대쉬보드 설치
node-red // node-red 실행
```

![스크린샷 2024-06-23 041310](https://github.com/sookite22/SmartDivice_24/assets/162407612/f5517438-86bb-445d-a0eb-2710d42ea0b8)
![스크린샷 2024-06-23 041342](https://github.com/sookite22/SmartDivice_24/assets/162407612/c8dd2758-862e-48c7-950d-2cbc20358da8)

* "Started flows"가 나타나면 성공이다. 

3. 브라우저 주소창에 "http://localhost:1880"를 입력한다. Node-RED는 1880 포트를 사용한다. 
그러면 다음과 같이 Node-RED 환경이 나타난다. 

![스크린샷 2024-06-23 042004](https://github.com/sookite22/SmartDivice_24/assets/162407612/4ec8fd64-b2e7-4f0a-b599-a48f2604a3a8)

### 노드 실행 환경에서 대쉬보드 설치
노드 실행 환경에서도 대쉬보드를 따로 설치할 수 있다. 

* __팔렛트 관리 > 설치 가능한 노드 > "dashboard" 검색_

![스크린샷 2024-06-24 162248](https://github.com/sookite22/SmartDivice_24/assets/162407612/f63cbd8b-693c-4d89-83fe-a00764a87118)
![스크린샷 2024-06-24 162427](https://github.com/sookite22/SmartDivice_24/assets/162407612/50c95b79-34d3-4c6f-8129-776e2d7a35de)
![스크린샷 2024-06-24 162521](https://github.com/sookite22/SmartDivice_24/assets/162407612/767ba2e7-52d3-40b2-bc92-6f718993ebdc)




# 후기
 
