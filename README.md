# 📜 이강민 Portfolio

> Embedded System & Hardware 중심의 개발 포트폴리오

## 👋 Intro

안녕하세요. 컴퓨터공학을 전공하며 **임베디드 시스템 및 하드웨어 개발**을 중심으로 프로젝트를 수행하는 이강민(Kangmin Lee)입니다.

STM32 펌웨어 개발, 회로·PCB 설계, 모델 기반 제어 및 3D 기구 설계를 통해 하드웨어와 소프트웨어를 통합하고 실제 동작하는 시스템을 구현해 왔습니다. Backend 및 AI/Data Analysis 분야의 개발 경험도 보유하고 있습니다.

<br />

# 🛠 Embedded System & Hardware

## Technical Skills

- **MCU** : STM32F405, STM32H743, ATmega128, Arduino
- **Firmware** : C, STM32 HAL
- **Interface & Control** : GPIO, Timer/PWM, UART, SPI, I²C, Sensor & Actuator Control
- **Model-Based Design** : MATLAB/Simulink, PID Control, C Code Generation, SIL
- **Hardware Design** : Schematic Design, PCB Layout & Routing, ERC/DRC Verification
- **Mechanical Design** : 3D CAD Modeling, 3D Printing
- **Tools** : STM32CubeMX, STM32CubeIDE, STM32CubeProgrammer, Microchip Studio, Altium Designer, Proteus, SOLIDWORKS, Serial Studio, QGroundControl, Git, GitHub

## Completed Projects

### 1. 🚁 STM32 Flight System (LKM_FC_V1)

> **개인 프로젝트 · 커스텀 드론 비행제어 시스템 개발**

- **분야** : Embedded System / PCB Design / Control Engineering
- **MCU** : STM32F405RGT6
- **기술** : C, STM32 HAL, Altium Designer, MATLAB/Simulink, Python
- **주요 구현**
  - 36 × 36 mm 4층 Flight Controller PCB 설계, 양면 SMT 제작 및 수동 납땜
  - BNO086, ICM-20602, LPS22HH 센서 인터페이스 및 iBUS 조종 입력·PWM 모터 제어
  - GPS(UBX) 수신, 무선 Telemetry 및 Serial Studio·QGroundControl 연동
  - MATLAB/Simulink 기반 Roll/Pitch 제어 모델 설계, C 코드 생성 및 SIL 검증
  - 실제 기체 통합, 수동 비행 시험 및 자세·모터 명령 데이터 분석

자체 제작한 비행제어 보드를 드론에 탑재하여 실제 비행에 성공했으며, 모델 기반 제어 개발과 실기체 시험을 통해 하드웨어 설계부터 시스템 통합까지 수행했습니다.

- [Project Repository](https://github.com/hjus36/STM32-Flight-System)
- [비행 영상](https://youtu.be/7cHwnUnRalQ)

<br />

---

### 2. 🔌 STM32H743 / ATmega128 PCB Design

> **대학 교과목 PCB 설계 프로젝트**

- **분야** : Embedded Hardware / PCB Design
- **MCU** : STM32H743VIT6, ATmega128
- **도구** : Altium Designer
- **주요 수행**
  - 데이터시트 기반 Schematic 및 Symbol / Footprint 구성
  - ATmega128 TQFP64, STM32H743 LQFP100 등 주요 Footprint 제작
  - Top / Bottom Layer 기반 2-layer PCB Layout 및 Routing
  - 전원선 폭 구분, GND Polygon / GND Via를 활용한 전원·접지 설계
  - DRC 검증 및 3D PCB Model 기반 기구물 적용 검토

두 MCU 기반 보드를 대상으로 회로도 작성부터 부품 라이브러리 제작, 배치·배선, 설계 검증 및 3D 검토까지 PCB 설계 전 과정을 수행했습니다.

- [Project Repository](https://github.com/hjus36/mcu-pcb-design)

<br />

---

### 3. 🧴 STM32 기반 자동 손세정제

> **대학 교과목 임베디드 시스템 프로젝트**

- **분야** : Embedded System / Mechanical Design
- **MCU** : STM32H743VIT6
- **기술** : C, STM32 HAL, GPIO, Timer/PWM
- **구성** : IR Sensor, MG995 Servo Motor, 3D-Printed Gear & Rack Mechanism
- **주요 구현**
  - IR 센서를 이용한 손 감지 및 TIM3 PWM 기반 Servo Motor 제어
  - 1회 자동 분사·복귀 및 반복 분사 방지 로직 구현
  - 기어·랙 기반 기구부 3D CAD 설계 및 3D 프린팅
  - 하드웨어 조립 후 실제 동작 검증

STM32 펌웨어 제어와 직접 설계한 기구부를 결합하여 실제 동작 가능한 자동 손세정제 시스템을 제작했습니다.

- [Project Repository](https://github.com/hjus36/stm32-auto-hand-sanitizer)

<br />

---

### 4. 🤖 Bedside SleepTech Robot Arm

> **창의적 종합설계 경진대회 (CDP, Capstone Design Project)**

- **분야** : Robotics / Embedded System / Edge AI / Computer Vision
- **역할** : Embedded, Hardware Control, 3D Printing, Edge Computing
- **시스템 구성** : SO-101 6-DoF Robot Arm, RGB Camera, ToF Sensor, 60 GHz FMCW Radar, Arduino, Jetson
- **주요 개발 내용**
  - **수면 전** : Vision AI 기반 얼굴·시선 추적, 스마트폰 자동 거치·충전 및 물품 전달
  - **수면 중** : 60 GHz FMCW Radar 기반 호흡·심박·자세 추적과 비접촉 수면 모니터링
  - **수면 후** : ToF 거리 피드백과 로봇팔 접촉을 활용한 무소음 타겟 기상 및 정보 브리핑
  - YOLO / MediaPipe 기반 멀티모달 타겟 검출 및 Visual Servoing
  - 50 Hz 선형 보간 궤적 생성, ToF Depth Feedback, 부하전류 기반 파지 검출 및 예외 발생 시 Home Position Rollback
  - SO-101 End-effector 재설계 및 구동계 개선, Arduino-메인 제어기 간 Serial 통신

공동 생활 공간의 수면 간섭을 줄이기 위해 **취침 전 편의 기능 → 비접촉 수면 모니터링 → 무소음 기상**을 연계하는 Bedside SleepTech 로봇 시스템 프로젝트입니다.

- [Project Repository](https://github.com/hjus36/cdp)

<br />

## Planned Projects

### 5. 🔥 다중 드론 기반 AI 산불 탐지 및 자율 진압 시스템

> **진로탐색학점제(CONNECT 프로젝트) · 파이어윙스**  
> **Status : Planned (2027년 1학기)**

- **분야** : UAV / Embedded System / GPS / AI / Robotics
- **예정 역할** : 기체 설계 및 GPS 신호처리
- **개발 목표**
  - 탐지 드론과 초기대응 드론의 협업 및 웹 통합 관제
  - Raspberry Pi 5 기반 불꽃·연기·사람 객체 탐지
  - 관리자 승인 기반 초기대응 및 자동 복귀
- **담당 예정 내용**
  - 기체 구조 설계, 출력·조립 및 무게중심 조정
  - GPS 데이터 수신·해석 및 오차 보정
  - 드론 위치 추적 및 좌표 데이터 연동

산불 조기 탐지와 초기대응을 목표로 하는 다중 드론 협업 시스템입니다. 현재 개발 시작 전이며, 위 내용은 팀의 개발 계획과 담당 예정 역할입니다.

<br />

# 💻 Backend & AI / Data Analysis

## Technical Skills

### Backend

- **Language** : Java
- **Framework** : Spring Boot 3, Spring Data JPA, Spring Security
- **Database** : MySQL
- **Development** : REST API, JWT Authentication, Gradle
- **Integration** : External API Integration, Mail Service, AI API Integration

### AI / Data Analysis

- **Language** : Python
- **Data Processing** : Pandas, NumPy
- **Machine Learning** : scikit-learn, Prophet
- **Computer Vision** : OpenCV
- **Experience** : Time-series Forecasting, Anomaly Detection, Image Processing
- **Tools** : Visual Studio, PyCharm, Git, GitHub

## Projects

### 6. ♻️ AI 기반 분리수거 가이드

> **멋쟁이사자처럼 대학 13기 중앙 해커톤 팀 프로젝트**  
> **2025 세종 DX 해커톤 (SW융합클러스터 인재상)**

- **역할** : Backend
- **기술** : Java, Spring Boot 3, Spring Data JPA, Spring Security, MySQL
- **주요 구현**
  - Spring Boot 기반 REST API 및 사용자 / 마이페이지 기능
  - 포인트 적립·사용 및 GPT 기반 분리배출 퀴즈
  - 문의 및 비밀번호 재설정 메일 기능
  - 외부 AI API 연동 및 영수증 OCR 인식 기능

AI 이미지 인식과 검색 기능을 활용해 사용자가 올바른 분리배출 방법을 확인할 수 있도록 지원하는 서비스입니다.

- [Team GitHub Organization](https://github.com/LIkeLion-Infinite-Loop)
- [시연 영상](https://www.youtube.com/shorts/zPq4j5eChCY)

<br />

---

### 7. 📊 다이나모미터 센서 데이터 분석 및 이상 탐지

> **인턴십 프로젝트**

- **분야** : Data Analysis / Machine Learning
- **기술** : Python, Pandas, NumPy, Prophet
- **주요 수행**
  - 다중 센서 데이터 전처리 및 연속 시간축 구성
  - RPM, Torque, Temperature, Pressure, Vibration 관계 및 상관 분석
  - Prophet 기반 단변량 / 다변량 시계열 예측
  - 진동 데이터 기반 이상치 탐지 및 이벤트 구간 시각화

다이나모미터 센서 데이터를 전처리하고 센서 간 관계를 분석한 뒤, 시계열 예측과 이상치 탐지를 수행했습니다.

- [Project Repository](https://github.com/hjus36/dynamometer-prophet)

<br />

## Projects in Progress

### 8. 🏭 제조공정 데이터 기반 품질위험 예측 및 공정편차 분석

> **충청권 특화산업연계 수요기반 ICT 현장적용 프로젝트 · 과제 6 · 무한루프**  
> **Status : In Progress**

- **분야** : Industrial AI / Data Analysis / Web Application
- **역할** : 팀 대표
- **담당 분야** : 데이터 전처리·분석, ML 모델 비교·검증, Backend/API 개발
- **기술** : Python, scikit-learn, XGBoost, FastAPI, SQLite, React
- **주요 개발 내용 (팀)**
  - 사출성형 공정 데이터 전처리 및 사후측정 변수 제외를 통한 데이터 누수 방지
  - Logistic Regression, Random Forest, XGBoost, SVM 비교 및 실험 그룹 기반 교차검증
  - 성능·일반화 조건을 통과한 모델의 서비스 반영 워크플로우 구축
  - CSV/Excel 업로드, 입력 검증, 품질위험 예측, 공정편차 분석 및 분석 이력 관리
  - FastAPI 기반 추론 API와 React 대시보드 연동, 통합 테스트 및 공개 체험 서비스 배포

사출성형 공정값을 기반으로 우선 검사할 부품과 정상 참고 범위를 벗어난 공정변수를 제시하는 연구용 MVP입니다. 공개 실험 자료로 검증했으며, 실제 기업 생산 데이터 기반 독립 검증 및 현장 적용은 후속 과제입니다.

- [Project Repository](https://github.com/hjus36/chungcheong-ICT-quality)
- [공개 체험 서비스](https://chungcheong-ict-quality.onrender.com)

<br />

# 📞 Contact

- **이메일** : [hjus36@naver.com](mailto:hjus36@naver.com)
- **GitHub** : [![GitHub](https://img.shields.io/badge/GitHub-hjus36-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/hjus36)
