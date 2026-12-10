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

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-approach-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-approach-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-approach-dark.svg">
  <img src="assets/panel-approach-light.svg" width="100%" alt="일하는 방식 세 단계가 신호선으로 이어진 루프: 계측으로 확인하고, 근거로 판정하고, 기록으로 넘긴다. 과열 원인을 교차 교환과 Vref 측정으로 모듈 불량까지 좁힘(Vref 1.58 V 고정), 결함 좌표로 Local 0.96을 기각하고 Donut + Scratch로 판정, 진행 보고서·작동 가이드·인수인계 문서 작성.">
</picture>

<details>
<summary>텍스트로 보기</summary>

- **계측으로 확인한다** — 증상으로 추정하기 전에 전압·신호·좌표부터 잰다. 과열의 원인을 교차 교환과 기준 전압(Vref) 측정으로 드라이버 모듈 불량까지 좁혔다. (Vref 1.58 V 고정 → 불량 모듈 분리)
- **근거로 판정한다** — 모델 점수를 그대로 믿지 않는다. 결함 좌표로 고리 각도와 선 길이를 다시 재서, 근거가 없는 판정은 이유와 함께 뺀다. (Local 0.96 기각 → Donut + Scratch)
- **기록으로 넘긴다** — 고친 것과 남은 한계를 수치와 함께 남기고, 다음 사람이 이어받을 수 있게 절차와 근거를 정리한다. (진행 보고서 · 작동 가이드 · 인수인계 문서)

</details>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-revisions-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-revisions-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-revisions-dark.svg">
  <img src="assets/panel-revisions-light.svg" width="100%" alt="개정 이력 A–E. A 반사로 이동량이 0으로 읽힘 → 공통 반사 무늬 제거·갠트리 이송량 배치, 결함 없는 스캔 검사 다이 43/44·오검출 0. B 다이 번호 좌우 반전 → 축 방향 설정, 놓침 6·오검출 5 → 0. C 손으로 옮긴 뒤 위치 어긋남 → 원점 확인 전 스캔 차단. D 격자 측정 실패 → 갠트리 이동량 기준, 분석 불가 4 → 0. E 고리를 Local로 오판 → 좌표 근거 검토, Donut + Scratch. 개발 스캔 기준.">
</picture>

<details>
<summary>텍스트로 보기</summary>

| REV | 기록 |
|:---:|---|
| **A** | **사진 사이 이동량이 0으로 읽혀 맵 합성이 어긋남**<br>원인 · 아크릴에 비친 링 조명·카메라가 모든 사진의 같은 자리에 찍힘<br>변경 · 공통 반사 무늬만 제거하고, 갠트리 이송량으로 사진 배치<br>결과 · 결함 없는 스캔에서 검사 다이 43/44, 오검출 0 |
| **B** | **다이 번호가 좌우로 뒤바뀜**<br>원인 · 갠트리 +X 방향이 웨이퍼의 왼쪽<br>변경 · 스캔 경로와 맵에 축 방향 설정 적용<br>결과 · 놓침 6 · 오검출 5 → 0 |
| **C** | **손으로 옮긴 뒤 스캔 위치가 어긋남**<br>원인 · 위치 센서가 없어 장치가 이동을 모름<br>변경 · 원점 확인 전에는 자동 스캔 차단(화면·서버 양쪽)<br>결과 · 서버 재시작 뒤 원점 확인 없이는 스캔이 시작되지 않음 |
| **D** | **격자를 못 찾아 분석할 수 없는 스캔**<br>원인 · 격자선이 사진 가장자리에 놓여 측정이 흔들림<br>변경 · 다이 간격을 갠트리 이동량 기준으로<br>결과 · 분석 불가 스캔 4 → 0 |
| **E** | **모델이 고리 모양 결함을 Local로 판정**<br>원인 · 모델 입력이 다이 단위 지도뿐<br>변경 · 결함 좌표로 고리 각도·선 길이를 재는 근거 검토<br>결과 · Local(0.96) 기각 → Donut + Scratch |

결과 수치는 개선에 사용한 같은 개발 스캔 기준입니다.

</details>

자세한 기록은 [Wafer Defect XAI](https://github.com/LabLinkedproject/Wafer_defect_XAI#문제-해결-사례)에 있습니다.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-bringup-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-bringup-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-bringup-dark.svg">
  <img src="assets/panel-bringup-light.svg" width="100%" alt="구동부 결선도와 기동 기록. 1 GPIO busy → 커널 선점 라인 3개(SD카드 전원 라인 포함) 확인, 배선 이설·영구 차단. 2 모터 무반응 → 로직 전원 레귤레이터 없음·EN 풀업, 3.3 V 병렬 공급·EN 접지·전원 단일 분배. 3 한 축 과열 → 교차 교환으로 모듈 불량, Vref 1.58 V 고정 확인, 모듈 분리 후 Vref 0.82·0.82·0.80 V.">
</picture>

<details>
<summary>텍스트로 보기</summary>

| CHK | 기록 |
|:---:|---|
| **1** | **GPIO 요청이 거부됨 (Device or resource busy)**<br>확인 · 라인별 점유 주체를 조회해 커널이 선점한 라인 3개를 찾음. 그중 1개는 SD카드 전원 라인<br>조치 · 배선 이설, 위험한 라인은 코드에서 영구 차단 |
| **2** | **배선·코드가 맞는데 모터 무반응**<br>확인 · 드라이버 확장 보드에 로직 전원 레귤레이터가 없고, EN 핀이 풀업<br>조치 · 3.3 V 병렬 공급, EN 접지 고정, 전원은 한 분배점에서 나누고 신호 접지는 한 점에서만 결선 |
| **3** | **한 축만 과열, 전류 조정 불가**<br>확인 · 교차 교환으로 불량이 모듈을 따라감을 확인, 멀티미터로 Vref가 1.58 V에 고정됨을 확인(목표 0.8 V)<br>조치 · 불량 모듈 분리, 세 축 Vref를 0.82 · 0.82 · 0.80 V로 설정 |

</details>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-roadmap-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-roadmap-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-roadmap-dark.svg">
  <img src="assets/panel-roadmap-light.svg" width="100%" alt="다음 개정 계획(미구현). 현재 루프에서 점선으로 갈라지는 F 결과 파일 입력, G 리뷰 최소화와 샘플링, H 현장 이력으로 원인 우도 재추정, I 승인 범위 공정 보정. 엔지니어 성장: 영어 회화, 광학 검사 원리, 팹 안전 절차.">
</picture>

<details>
<summary>텍스트로 보기</summary>

- **F · 실제 검사 결과로 입력 교체** — 모형 촬영 대신 검사 장비가 내는 결함 결과 파일(좌표·크기·종류)을 분류 단계에 바로 넣는다. *검증: 기존 판정과 병행해 패턴 일치율*
- **G · 리뷰 최소화와 샘플링** — 근거가 맞는 웨이퍼는 통과시키고, 어긋나거나 애매한 웨이퍼만 리뷰한다. 결함이 몰린 구역을 샘플에 우선 반영한다. *검증: 놓친 결함, 리뷰 건수와 시간*
- **H · 원인 확률을 현장 이력으로** — 전문가 추정 우도를 설비 기록(FDC)·정비 이력, 원인이 확인된 과거 웨이퍼와의 유사도로 다시 추정한다. *검증: 원인 1순위 적중률, 확인 질문 수*
- **I · 승인 범위의 공정 보정** — 판정과 원인을 수치로 넘겨 다음 로트 레시피를 미세 조정한다. 사람이 승인한 범위 안에서만. *검증: 보정 전후 같은 패턴의 재발률*
- **엔지니어로서 다음 단계** — 장비 문제와 조치를 영어로 보고하는 회화 역량, 명시야·암시야·레이저 산란 같은 광학 검사 원리, 잠금·표지(LOTO)와 화학물질 대응 같은 팹 안전 절차를 먼저 익힌다.

모두 아직 하지 않은 계획입니다. 프로젝트 쪽 상세는 [현업 적용 방향](https://github.com/LabLinkedproject/Wafer_defect_XAI#로드맵)에 있습니다.

</details>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-projects-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-projects-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-projects-dark.svg">
  <img src="assets/panel-projects-light.svg" width="100%" alt="도면 목록. WDX-01 Wafer Defect XAI(졸업작품, 2인 팀 팀장), CB-01 CodeBento 웹 콘솔(SoftBank Hackathon 2025 본선, 프론트엔드 단독), CH-01 Cherry Chatbot(Term 1, 프론트엔드 참여), DQ-01 DataQ Seat Watcher(개인), TR-01 AI 트레이딩 보조(개인, 비공개).">
</picture>

저장소: [Wafer Defect XAI](https://github.com/LabLinkedproject/Wafer_defect_XAI) · [CodeBento 웹 콘솔](https://github.com/SOFTBANK-Hackaton-Final-Pink/pink_frontend) · [Cherry Chatbot](https://github.com/sungwoocse/SB_Hackathon_Cherry_Chatbot) · [DataQ Seat Watcher](https://github.com/miscellany-lab/dataq-seat-watcher) · AI 트레이딩 보조(비공개)

<details>
<summary>텍스트로 보기</summary>

| 도면 | 프로젝트 | 범위 | 역할 · 기술 |
|---|---|---|---|
| WDX-01 | Wafer Defect XAI | 모형 웨이퍼 결함 검사·원인 추론 시스템 (졸업작품, 2026.05–11) | 2인 팀 팀장 · Python · OpenCV · ONNX |
| CB-01 | CodeBento 웹 콘솔 | 서버리스 코드 실행 서비스 화면. 늦게 오는 비동기 결과를 진행 상태와 실행 기록으로 보여 줌 (SoftBank Hackathon 2025 본선, 6인) | 프론트엔드 단독 · Next.js · TypeScript |
| CH-01 | Cherry Chatbot | 챗봇 서비스 프론트엔드 초기 구성 (SoftBank Hackathon 2025 Term 1) | 프론트엔드 참여 · TypeScript |
| DQ-01 | DataQ Seat Watcher | 고사장 잔여좌석 OCR 알림 도구. 자동 접수·차단 우회 없이 설계 (2026.07–08) | 개인 · Python · Tesseract |
| TR-01 | AI 트레이딩 보조 (비공개) | 위험 점검과 사람 승인을 모두 통과해야만 주문되는 모의 계좌 시스템 | 개인 · Python · Claude Code |

</details>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-bom-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-bom-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-bom-dark.svg">
  <img src="assets/panel-bom-light.svg" width="100%" alt="자재 목록. 장치: Orange Pi 5, NEMA17 스텝모터 3개(두 축), DRV8825 드라이버 3개, USB 카메라·링 조명, 12 V 10 A 전원, 디지털 멀티미터. 소프트웨어: Python·OpenCV·NumPy, PyTorch·ONNX, Flask·JavaScript, Next.js·TypeScript, Linux·Git, Claude Code.">
</picture>

<details>
<summary>텍스트로 보기</summary>

- **장치** — Orange Pi 5 × 1 · NEMA17 스텝모터 × 3 (두 축) · DRV8825 드라이버 × 3 · USB 카메라 × 1, 링 조명 · 12 V 10 A 모터 전원 · 디지털 멀티미터 (Vref·전압·도통)
- **소프트웨어** — Python · OpenCV · NumPy · PyTorch(학습) · ONNX(추론) · Flask · JavaScript · Next.js · TypeScript · Linux(systemd) · Git · AI 코딩 도구(Claude Code)

</details>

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
