## 반도체 검사 문제를 장치부터 원인 추론까지

### 대표 프로젝트 · [Wafer Defect XAI](https://github.com/LabLinkedproject/Wafer_defect_XAI)

직접 구성한 스캔 장치로 결함을 모사한 웨이퍼를 촬영해, **결함 검출 → 패턴 분류(ADC) → 판정 근거 → 원인 공정 추론**을 잇는 검사 시스템입니다. (졸업작품, 2인)

| 영역 | 풀었던 문제 |
|---|---|
| 검사 알고리즘 | 잡음을 지우는 규칙이 실제 결함까지 지우는 문제를 측정값 분포로 구분 |
| 광학 · 좌표 정합 | 고정 반사로 인한 맵 합성 실패, 다이 좌표 좌우 반전 |
| 장비 안정성 | 보드 재부팅 원인 추적, 원점 상실을 막는 인터록 |
| 판정 기준 | 시험 데이터로 계산한 관리 한계가 무력화되는 문제 |

➡️ **[문제 해결 사례 보기](https://github.com/LabLinkedproject/Wafer_defect_XAI#문제-해결-사례)**

`Python` `OpenCV` `ONNX` `PyTorch` `Flask` `Orange Pi (Linux)` `스텝모터 제어`

### 그 밖의 프로젝트

| 프로젝트 | 내용 | 다룬 과제 |
|---|---|---|
| [CodeBento 웹 콘솔](https://github.com/SOFTBANK-Hackaton-Final-Pink/pink_frontend) | SoftBank Hackathon 2025 본선, 6인. 프론트엔드 | 바로 끝나지 않는 코드 실행의 상태를 보여 주는 화면 |
| [Cherry Chatbot](https://github.com/sungwoocse/SB_Hackathon_Cherry_Chatbot) | SoftBank Hackathon 2025 Term 1. 프론트엔드 참여 | 팀 대시보드 연동 |
| [DataQ Seat Watcher](https://github.com/miscellany-lab/dataq-seat-watcher) | 개인. 좌석 알림 도구 | 자동화 차단·OCR 오류라는 제약 안에서 대안 설계 |
| AI 트레이딩 보조 시스템 (비공개) | 개인. 모의 계좌 | 점검에 실패하면 멈추는 안전 설계 |
