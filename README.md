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
  <img src="assets/panel-approach-light.svg" width="100%" alt="일하는 방식: 계측으로 확인하고, 근거로 판정하고, 기록으로 넘긴다. 과열 원인을 교차 교환과 Vref 측정으로 모듈 불량까지 좁힘(Vref 1.58 V 고정), 결함 좌표로 Local 0.96을 기각하고 Donut + Scratch로 판정, 진행 보고서·작동 가이드·인수인계 문서 작성.">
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
  <img src="assets/panel-bringup-light.svg" width="100%" alt="구동부 기동 기록. H1 GPIO busy → 커널 선점 라인 3개(SD카드 전원 라인 포함) 확인, 배선 이설·영구 차단. H2 모터 무반응 → 로직 전원 레귤레이터 없음·EN 풀업, 3.3 V 병렬 공급·EN 접지·전원 단일 분배. H3 한 축 과열 → 교차 교환으로 모듈 불량, Vref 1.58 V 고정 확인, 모듈 분리 후 Vref 0.82·0.82·0.80 V.">
</picture>

<details>
<summary>텍스트로 보기</summary>

| CHK | 기록 |
|:---:|---|
| **H1** | **GPIO 요청이 거부됨 (Device or resource busy)**<br>확인 · 라인별 점유 주체를 조회해 커널이 선점한 라인 3개를 찾음. 그중 1개는 SD카드 전원 라인<br>조치 · 배선 이설, 위험한 라인은 코드에서 영구 차단 |
| **H2** | **배선·코드가 맞는데 모터 무반응**<br>확인 · 드라이버 확장 보드에 로직 전원 레귤레이터가 없고, EN 핀이 풀업<br>조치 · 3.3 V 병렬 공급, EN 접지 고정, 전원은 한 분배점에서 나누고 신호 접지는 한 점에서만 결선 |
| **H3** | **한 축만 과열, 전류 조정 불가**<br>확인 · 교차 교환으로 불량이 모듈을 따라감을 확인, 멀티미터로 Vref가 1.58 V에 고정됨을 확인(목표 0.8 V)<br>조치 · 불량 모듈 분리, 세 축 Vref를 0.82 · 0.82 · 0.80 V로 설정 |

</details>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-roadmap-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-roadmap-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-roadmap-dark.svg">
  <img src="assets/panel-roadmap-light.svg" width="100%" alt="다음 개정 계획(미구현). 프로젝트: F 실제 검사 결과(좌표·크기·종류)로 입력 교체, G 원인 확률을 설비 기록·정비 이력·과거 웨이퍼 유사도로 재추정, H 리뷰 최소화. 엔지니어: 영어로 설명하기, 광학 검사 원리, 현장 안전과 절차.">
</picture>

<details>
<summary>텍스트로 보기</summary>

- **F · 실제 검사 결과로 입력 교체** — 모형 촬영 대신 검사 장비가 내는 결함 결과(좌표·크기·종류)를 받아, 패턴·근거·원인 단계를 그대로 돌린다.
- **G · 원인 확률을 현장 이력으로** — 지금의 원인 우도는 전문가 추정값이다. 설비 기록·정비 이력, 원인이 확인된 과거 웨이퍼와의 유사도로 다시 추정한다.
- **H · 리뷰 최소화** — 근거가 맞는 웨이퍼는 리뷰 없이 넘기고, 근거가 어긋나거나 애매한 웨이퍼와 구역만 사람에게 보낸다.
- **영어로 설명하기** — 장비 문제와 조치를 영어로 보고하고 협업할 수 있도록 회화 역량을 키운다.
- **광학 검사 원리** — 명시야·암시야, 레이저 산란 검사와 감도·nuisance의 관계를 공부한다.
- **현장 안전과 절차** — 잠금·표지(LOTO), 화학물질 대응 같은 팹 안전 절차를 먼저 익힌다.

모두 아직 하지 않은 계획입니다. 프로젝트 쪽 상세는 [현업 적용 방향](https://github.com/LabLinkedproject/Wafer_defect_XAI#로드맵)에 있습니다.

</details>

<a href="https://github.com/SOFTBANK-Hackaton-Final-Pink/pink_frontend">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/card-codebento-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/card-codebento-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-codebento-dark.svg">
  <img src="assets/card-codebento-light.svg" width="100%" alt="CodeBento 웹 콘솔 카드: SoftBank Hackathon 2025 본선, 6인 팀, 프론트엔드 단독. 서버리스 코드 실행 서비스의 화면.">
</picture>
</a>

<a href="https://github.com/sungwoocse/SB_Hackathon_Cherry_Chatbot">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/card-cherry-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/card-cherry-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-cherry-dark.svg">
  <img src="assets/card-cherry-light.svg" width="100%" alt="Cherry Chatbot 카드: SoftBank Hackathon 2025 Term 1 팀 프로젝트, 프론트엔드 참여.">
</picture>
</a>

<a href="https://github.com/miscellany-lab/dataq-seat-watcher">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/card-dataq-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/card-dataq-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-dataq-dark.svg">
  <img src="assets/card-dataq-light.svg" width="100%" alt="DataQ Seat Watcher 카드: 개인 프로젝트, 고사장 잔여좌석 OCR 알림 도구.">
</picture>
</a>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/card-trader-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/card-trader-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-trader-dark.svg">
  <img src="assets/card-trader-light.svg" width="100%" alt="AI 트레이딩 보조 카드: 개인 프로젝트, 비공개 저장소. 위험 점검과 사람 승인을 통과해야만 주문.">
</picture>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/panel-bom-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/panel-bom-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-bom-dark.svg">
  <img src="assets/panel-bom-light.svg" width="100%" alt="자재 목록. 장치: Orange Pi 5, NEMA17 스텝모터 3개(두 축), DRV8825 드라이버 3개, USB 카메라·링 조명, 12 V 10 A 전원, 디지털 멀티미터. 소프트웨어: Python·OpenCV·NumPy, PyTorch·ONNX, Flask·JavaScript, Next.js·TypeScript, Linux·Git, Claude Code.">
</picture>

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
