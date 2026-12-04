# 곽용진

AI와 나누는 대화를 제품으로 기획·개발·출시하고 사용 데이터로 고칩니다.

- **하나비** (소프트웨어 마에스트로 17기): 출시 한 달 만에 가입 6,874명 · DAU 최고 1,464명
- **콜록**: 모두의 창업 1라운드 진출(2라운드 심사 중) · 멋쟁이사자처럼대학 14기 중앙해커톤 AAC 트랙 2위

## 대표 프로젝트

### 하나비 — 캐릭터와 음성으로 대화하며 배우는 일본어 앱

<p>
  <img src="assets/hanabi_01_hero_home_v3.jpg" width="24%" alt="하나비 홈 화면">
  <img src="assets/hanabi_02_freechat.jpg" width="24%" alt="유이와 실시간 일본어 회화">
  <img src="assets/hanabi_03_report.jpg" width="24%" alt="대화 뒤 복습 리포트">
  <img src="assets/hanabi_04_curriculum.jpg" width="24%" alt="글자부터 회화까지 학습 경로">
</p>

- **역할**: 기획·BM, 자유대화 백엔드, 운영 (소프트웨어 마에스트로 17기 팀 「아이돌 어텐션」)
- **성과**: 2026.11.03 iOS·Android 출시 → 12.04까지 가입 6,874명 · DAU 최고 1,464명(11.26)
- **기획·BM**
  - 학습용 실전 대화는 전체 사용자, 유이와의 자유 대화는 월 패스 전용으로 나눠 결제 동기 설계
  - 턴제 → 하루 시간제(무료 5분) 전환, 대화 원가 기준으로 패스 4등급의 가격·대화 시간·기억 범위 결정
  - 일본 스토어 출시와 엔화 결제 오픈
- **캐릭터 대화**: 유이 지시문을 실전 Ver20·자유대화 Ver15까지 개선, 가상 사용자 대화로 어색한 장면 수정
- **장기 기억**: 항목 단위 기억 갱신, 운영 데이터로 요금제별 기억 상한 결정
- **실시간 음성·운영**: LiveKit 대화 워커, 음성 인식 오류 사전 보정, 무중단 배포·모니터링·쿠폰 운영 콘솔, 대화 1분당 원가 산정
- **기술**: Python · FastAPI · PostgreSQL · Redis · LiveKit · Docker · LLM API

[App Store](https://apps.apple.com/kr/app/id6828335335) · [Google Play](https://play.google.com/store/apps/details?id=com.idolattention.hanabi) · [소개 웹](https://hanabiapp.com) · **[자세히 보기 →](https://github.com/Frekion2002/hanabi-portfolio)**

### 콜록 — 안부 통화로 만드는 부모님 건강 리포트

**모두의 창업 1라운드 진출, 2라운드 심사 중** · 멋쟁이사자처럼대학 14기 중앙해커톤 AAC 트랙 2위(128팀 중) · 전체 장려상(317팀 중)

<img src="assets/notion/collog_screens.jpg" width="72%" alt="콜록 Android 화면 — 월간 리포트, 통화 화면, 타임라인 (체험용 시험 데이터)">

- **역할**: 기획·BM, 서버, Android 앱 (멋쟁이사자처럼 14기 팀)
- **출시**: App Store 출시, Google Play 정식 출시 진행 중
- **기획·BM**
  - 무료·프리미엄(월 13,000원) 구독, 2주 무료 체험, 가족이 함께 쓰는 월 분석 시간
  - 부모·자녀 역할 구분 없이 가족 누구나 서로 통화하는 구조로 전환
  - 의료 경계(진단·치료 지시 없음), 위험 표현 응급 안내, 건강 정보 별도 동의
- **서버**: 통화 분석, 리포트·타임라인, 구독 결제(RevenueCat) 개발·운영
- **클라이언트**: iOS 앱을 Kotlin·Jetpack Compose로 옮겨 Android 앱 단독 개발, iOS 개선 병행
  - 사업계획서 기능(월간 리포트, 진료 전 요약 PDF, 증상 기록)을 서버·iOS·Android에 구현
- **기술**: FastAPI · LiveKit · PostgreSQL · Kotlin · Jetpack Compose

[App Store](https://apps.apple.com/kr/app/id6802965880) · [Collog-Server](https://github.com/Collog-App/Collog-Server) · [Collog-Android](https://github.com/Collog-App/Collog-Android) · [Collog-iOS](https://github.com/Collog-App/Collog-iOS)

### 시로 — AI 버튜버 프로토타입 (이틀)

- 페르소나를 요청마다 주입하는 프록시, 4단계 킬 스위치, 입출력 키워드 필터(316개·11분류)
- 캐릭터 지시문만으로는 막지 못하는 공격을 확인하고 LLM 바깥 안전장치로 대응

[Vtuber 저장소](https://github.com/Frekion2002/Vtuber)

## 그 밖의 프로젝트

| 프로젝트 | 내용 | 기술 |
| --- | --- | --- |
| [SIG:AI 가맹점 폐업 위험 예측](https://github.com/Endless-Passion/sig__ai) | 연합 해커톤 우수상(2등). 매출·고객 데이터로 폐업 위험 3단계 예측, Flask API 제공 | XGBoost, Docker |
| [운전자 행동 분류](https://github.com/Frekion2002/State-Farm-Distracted-Driver-Detection) | Kaggle State Farm. 머리·손 영역 Multi-Stream ResNet + KNN 후처리 | PyTorch, YOLOv8-pose |
| [도로 재난 탐지](https://github.com/Frekion2002/Traffic_Disaster_Detection) | CCTV 홍수·화재·사고·싱크홀 탐지, mAP50 0.88 | YOLOv8, Optuna |
| [돌아봄](https://github.com/1Hosun-ton/backend) | 멋쟁이사자처럼 1호선톤 AI 소비 습관 웹앱(디자인·AI) | Gemini |

## 수상

| 시기 | 수상 | 프로젝트 |
| --- | --- | --- |
| 2026.08 | 멋쟁이사자처럼대학 14기 중앙해커톤 AAC 트랙 2위(128팀 중), 전체 장려상(317팀 중) | 콜록 |
| 2026.05 | 서울과학기술대학교 인공지능응용학과 캡스톤디자인 데모데이 특별상 | YOLO26-SAM2.1 초음파 혈관 분할 |
| 2025.11 | 서울과학기술대학교 컴퓨터공학과 동아리 연합 해커톤(EC·TCP·NL) 우수상(2등) | SIG:AI |

## 활동

| 기간 | 활동 |
| --- | --- |
| 2026 ~ 현재 | 소프트웨어 마에스트로 17기 — 하나비 기획·개발·운영 |
| 2026 ~ 현재 | 모두의 창업 — 콜록 (1라운드 진출, 2라운드 심사 중) |
| 2026.01 ~ 2027.01 | 멋쟁이사자처럼 14기 학술부 운영진 |
| 2025.09 ~ 2026.06 | 인공지능응용학과 캡스톤디자인 — 초음파 경동맥 분할 SAM 프롬프트 자동화 |
| 2025.06 ~ 2026.06 | HCIR Lab 학부연구생 |
| 2025.09 ~ 2025.11 | AI 데이터 분석 경진대회 — 시장 상권 분석 |
| 2025 | 개발 동아리 Endless Creation 35기 학술부장 — 신입생 C·알고리즘 스터디 운영 |
| 재학 | 서울과학기술대학교 컴퓨터공학과·인공지능응용학과 복수전공 |

## 기술

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)

- 알고리즘: 백준 플래티넘 4

## 일하는 방식

- AI로 구현하고, 무엇을 왜 만들지와 결과 검증은 직접
- 버그는 재현·관찰·가설로 좁혀 하나씩 수정
- 지시문 버전과 운영 결정의 근거를 기록
