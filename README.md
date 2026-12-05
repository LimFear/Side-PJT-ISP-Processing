본 프로젝트는 `자율주행 차선 인식을 위한 FPGA 기반 환경 적응형 ISP 설계 및 성능 분석` 을 주제로 진행한다.

FPGA board : DE1-SoC, Raspberry Pi5

Programing Language : Verilog HDL, Python

개발 기간 : 2026.09.28 ~

## 설계 상태 — 2026.12.03

12월 1일 인계서를 기준으로 RTL 아키텍처와 인터페이스를 설계 중이다. D8M의 RAW는 DCFIFO를 통과한 뒤 BLC 전 통계기로 분기한다. 영상은 BLC → Demosaic → RGB AWB → Denoise → CCM → Gamma → RGB888 → YCbCr 순으로 처리하는 설계다. HPS가 세 적응 블록의 설정을 결정하고 Pi5는 차선 검출 피드백을 제공한다. 실제 구현과 실기 검증 범위는 아래 기록에 있다.

로컬 작업 공간의 설계 기준은 `ISP_to_RP_Codex_Handoff/docs/RTL_Architecture_Handoff.md`, 마일스톤과 검증 근거는 `ISP_to_RP_Codex_Handoff/docs/CURRENT_STATE.md`에 있다.

## 첫 구현 검증 기록 — 2026.09.29

첫 구현으로 반복 RAW 입력과 Black Level Correction(BLC)을 추가했다.
Verilog RTL, Python 기준 모델, 자동 비교 테스트벤치를 관리할 예정이다.

- BLC: 8/10/12-bit, 하한 포화, bypass, 프레임 시작에서 설정 적용.
- RAW 재생: 초기화 ROM 반복 출력, pause/resume, SOF/EOL 정렬.
- 검증: Python 12 tests 및 Questa 단독/통합 시뮬레이션 통과, 수치 오차 0.
- Quartus 평가: RAW 재생+BLC 연결 58 ALM/54 registers, 50 MHz 가상 I/O 조건에서 타이밍 통과. 보드 실기 검증은 별도.
- 카메라 예제: 독립 재빌드와 SOF 생성 성공. 타이밍 위반이 남아 있으며 새 SOF의 실기 동작은 미검증.

현재 구현은 작업 공간의 `ISP_to_RP_Codex_Handoff/`와 `bringup/`에 있으며,
이 `github/` 저장소에는 아직 구현 소스가 포함되지 않았다.
작업 공간 루트에서 다음 명령으로 검증한다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\ISP_to_RP_Codex_Handoff\scripts\run-blc.ps1
```

실행 안내: `ISP_to_RP_Codex_Handoff/docs/RAW_BLC_MILESTONE.md`.
측정값: `ISP_to_RP_Codex_Handoff/results/blc/manifest.json`과 원시 CSV/로그.
HPS 제어, 전체 ISP, Raspberry Pi 차선 검출은 후속 개발 범위다.
