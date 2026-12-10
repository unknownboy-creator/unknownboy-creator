<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="계장 루프 도면 형식의 배너. 웨이퍼 결함 검사 루프(모터 3개·축 2개 → 촬영 → 맵 합성 → 결함 검출 → 패턴 분류 → 근거 검토 → 원인 추론 → 대시보드)가 신호선으로 이어져 있고, 표제란에 박석영 · 장치·비전·AI 엔지니어, 연락처 scda157@naver.com이 적혀 있다.">
</picture>

<a href="https://github.com/LabLinkedproject/Wafer_defect_XAI">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flagship-dark.svg">
  <img src="assets/flagship-light.svg" width="100%" alt="대표 프로젝트 Wafer Defect XAI로 가는 카드. 모형 웨이퍼 결함 검사 시스템, 2인 팀 팀장, 2026.05–11. 오른쪽에 11-18 16:23 스캔의 다이 판정 맵(불량 30, 재검사 1, 정상 13).">
</picture>
</a>

**[Wafer Defect XAI](https://github.com/LabLinkedproject/Wafer_defect_XAI)** · 모형 웨이퍼 결함 검사 시스템 · 2인 팀 팀장 · 2026.05–11

장치를 직접 조립·배선하고, 신호가 장치에서 판단까지 이어지는지 끝까지 확인하는 엔지니어입니다.
모형 웨이퍼 검사 장치를 만들며 모터 구동·영상 정합·결함 검출·패턴 분류·원인 추론을 한 흐름으로 이었습니다.
문제 정의·판단·실물 검증은 직접 하고, 구현은 AI 코딩 도구와 협업합니다.
관심 분야는 반도체 검사·계측 장비의 현장 지원과 문제 해결입니다.

## 개정 이력

대표 프로젝트에서 현상을 수치로 확인하고, 원인을 좁혀 고친 기록입니다.

| REV | 기록 |
|:---:|---|
| **A** | **사진 사이 이동량이 0으로 읽혀 맵 합성이 어긋남**<br>원인 · 아크릴에 비친 링 조명·카메라가 모든 사진의 같은 자리에 찍힘<br>변경 · 공통 반사 무늬만 제거하고, 갠트리 이송량으로 사진 배치<br>결과 · 결함 없는 스캔에서 검사 다이 43/44, 오검출 0 |
| **B** | **다이 번호가 좌우로 뒤바뀜**<br>원인 · 갠트리 +X 방향이 웨이퍼의 왼쪽<br>변경 · 스캔 경로와 맵에 축 방향 설정 적용<br>결과 · 놓침 6 · 오검출 5 → 0 |
| **C** | **손으로 옮긴 뒤 스캔 위치가 어긋남**<br>원인 · 위치 센서가 없어 장치가 이동을 모름<br>변경 · 원점 확인 전에는 자동 스캔 차단(화면·서버 양쪽)<br>결과 · 서버 재시작 뒤 원점 확인 없이는 스캔이 시작되지 않음 |
| **D** | **격자를 못 찾아 분석할 수 없는 스캔**<br>원인 · 격자선이 사진 가장자리에 놓여 측정이 흔들림<br>변경 · 다이 간격을 갠트리 이동량 기준으로<br>결과 · 분석 불가 스캔 4 → 0 |
| **E** | **모델이 고리 모양 결함을 Local로 판정**<br>원인 · 모델 입력이 다이 단위 지도뿐<br>변경 · 결함 좌표로 고리 각도·선 길이를 재는 근거 검토<br>결과 · Local(0.96) 기각 → Donut + Scratch |

결과 수치는 개선에 사용한 같은 개발 스캔 기준입니다. 자세한 기록은 [Wafer Defect XAI](https://github.com/LabLinkedproject/Wafer_defect_XAI#문제-해결-사례)에 있습니다.

## 구동부 기동 기록

모형 장치의 모터 구동부를 처음 살릴 때, 증상을 계측으로 가려낸 기록입니다.

| CHK | 기록 |
|:---:|---|
| **H1** | **GPIO 요청이 거부됨 (Device or resource busy)**<br>확인 · 라인별 점유 주체를 조회해 커널이 선점한 라인 3개를 찾음. 그중 1개는 SD카드 전원 라인<br>조치 · 배선 이설, 위험한 라인은 코드에서 영구 차단 |
| **H2** | **배선·코드가 맞는데 모터 무반응**<br>확인 · 드라이버 확장 보드에 로직 전원 레귤레이터가 없고, EN 핀이 풀업<br>조치 · 3.3 V 병렬 공급, EN 접지 고정, 전원은 한 분배점에서 나누고 신호 접지는 한 점에서만 결선 |
| **H3** | **한 축만 과열, 전류 조정 불가**<br>확인 · 교차 교환으로 불량이 모듈을 따라감을 확인, 멀티미터로 Vref가 1.58 V에 고정됨을 확인(목표 0.8 V)<br>조치 · 불량 모듈 분리, 세 축 Vref를 0.82 · 0.82 · 0.80 V로 설정 |

## 도면 목록

| 도면 | 프로젝트 | 역할 · 기술 |
|---|---|---|
| WDX&nbsp;01 | **[Wafer Defect XAI](https://github.com/LabLinkedproject/Wafer_defect_XAI)**<br>모형 웨이퍼 결함 검사 · 원인 추론 (졸업작품, 2026.05–11) | 2인 팀 팀장<br>Python · OpenCV · ONNX · Orange Pi 5 |
| CB&nbsp;01 | **[CodeBento 웹 콘솔](https://github.com/SOFTBANK-Hackaton-Final-Pink/pink_frontend)**<br>서버리스 코드 실행 서비스 화면 (SoftBank Hackathon 2025 본선, 6인) | 프론트엔드 단독<br>Next.js · TypeScript |
| CH&nbsp;01 | **[Cherry Chatbot](https://github.com/sungwoocse/SB_Hackathon_Cherry_Chatbot)**<br>SoftBank Hackathon 2025 Term 1 팀 프로젝트 | 프론트엔드 참여<br>TypeScript |
| DQ&nbsp;01 | **[DataQ Seat Watcher](https://github.com/miscellany-lab/dataq-seat-watcher)**<br>고사장 잔여좌석 OCR 알림 도구 | 개인<br>Python · Tesseract |
| TR&nbsp;01 | **AI 트레이딩 보조** (비공개 저장소)<br>사람 승인을 거쳐야만 주문되는 모의 계좌 시스템 | 개인<br>Python · Claude Code |

## 자재 목록

| 구분 | 품목 |
|---|---|
| 장치 | Orange Pi 5 × 1 · NEMA17 스텝모터 × 3 · DRV8825 드라이버 × 3 · USB 카메라 × 1 · 12 V 10 A 전원 |
| 측정 | 디지털 멀티미터(Vref·전압·도통) · 상태 기록(온도·부하·메모리 10초 간격) |
| 영상 · AI | Python · OpenCV · NumPy · PyTorch(학습) · ONNX(추론) |
| 서버 · 화면 | Flask · JavaScript · Next.js · TypeScript |
| 운영 | Linux(systemd) · Git · AI 코딩 도구(Claude Code) |

## In English

I build and bring up hardware, then follow the signal from the motor to the decision.
I built a wafer inspection rig (three stepper motors on a two-axis gantry, a USB camera, Orange Pi 5) with die-to-die defect detection, CNN pattern classification, geometric evidence checks and Bayesian root-cause hypotheses.
I debugged its drive train by measurement: kernel-claimed GPIO lines, a missing driver logic supply, and a faulty driver module isolated by cross-swap and Vref checks.
Problem definition, judgment and physical verification are mine; implementation is done together with an AI coding tool.

연락: [scda157@naver.com](mailto:scda157@naver.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" width="100%" alt="도면 끝. 박석영, scda157@naver.com, 개정 E, 2026.12">
</picture>
