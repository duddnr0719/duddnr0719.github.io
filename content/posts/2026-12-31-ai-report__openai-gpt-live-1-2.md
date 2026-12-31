---
weight: 238
title: "OpenAI GPT-Live-1.2 — 듣기 · 말하기에 실시간 full-duplex 비디오를 더한다"
date: 2026-12-31T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 듣기와 말하기만 되던 OpenAI GPT-Live가 실시간 카메라 · 화면 공유까지 동시에 처리하는 full-duplex 비디오 모델로 올라왔음 !

# 개요
- 무엇 : OpenAI가 실시간 비디오를 네이티브로 지원하는 `GPT-Live-1.2`와 오디오 전용 `GPT-Live-1.2 Quip`을 공개함 — 2026.12.18 (시스템 카드 기준)
- 한 줄 정의 : GPT-Live-1.2는 말하면서 동시에 듣고 영상을 보며, 복잡한 추론과 도구 실행은 백엔드 모델에 넘기는 실시간 대화 모델이다.
- 원문 : [Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2)

# 그래서 도대체 뭔데 ?
- 기존 GPT-Live-1 · 1.1은 음성 전용이었고, 실시간 비디오 대화는 턴 기반 Advanced Voice Mode (AVM)가 맡았음.
- GPT-Live-1.2는 full-duplex 구조를 비디오로 넓혀, 카메라나 공유 화면을 계속 보면서 발화 도중에도 응답을 고치거나 먼저 말을 걸 수 있음.
	- 💡 full-duplex 비디오 : 상대방 말이 끝나길 기다리지 않고 듣기 · 말하기 · 영상 보기를 동시에 처리하는 방식.
	- 💡 delegation (위임) : 실시간 대화를 맡은 프런트엔드가 도구 실행이나 복잡한 추론을 별도 백엔드 모델로 넘기는 구조.
- ChatGPT(Plus · Pro · Business · Enterprise)와 Codex · Dots 기본 음성 모델로 적용됐고, ChatGPT iOS · Android 라이브 비디오 · 화면 공유도 은퇴한 AVM 대신 맡음. Free · Go용 `GPT-Live-1.2 Quip`은 오디오 전용이며 API는 미지원.

# 어떻게 동작하나 ?
1. 프런트엔드 — 시청각 스트림 실시간 처리
	- 카메라 · 공유 화면 프레임을 연속 샘플링해 음성과 함께 읽고, 소음 속에서도 화자와 자신을 부르는 발화를 구분함.
	- 도구 직접 호출은 불가하며 백엔드 위임 또는 통화 종료만 가능함.
	→ 프런트엔드는 대화만 맡고, 권한 확인 · 시스템 실행 · 백엔드 가드레일은 백엔드와 앱 쪽에 둠.
2. 백엔드 위임 — Responses · client delegation
	- 위임 시 요청 원문(비디오 활성 시 프레임 포함 가능)을 백엔드에 넘기며, 사용자가 끼어들어도 백엔드 작업은 계속 돌 수 있음.
	- OpenAI 중계형 `Responses delegation`과 자체 하네스를 붙이는 `client delegation` 중 하나를 세션 생성 시 고름.
	→ 대화를 이어가며 웹 검색 · 주문 조회 · 기기 설정을 백엔드에서 처리함.
3. 연결 · 발화 제어 — WebRTC · `speech_eagerness`
	- `v1/live/sessions`(`gpt-live-1.2`)는 audio · text · video 입력과 audio · text 출력을 지원하고, WebRTC 단일 연결로 통화 중 카메라를 켜고 끔(음성용 WebSockets · SIP, 제어용 `sideband` 지원).
	- `speech_eagerness`로 말 멈춤 뒤 응답 시작 속도를 조절함.
	→ WebRTC로 실시간 시각 · 음성 에이전트를 만들고, 기존 통화 · 오디오 스택(LiveKit · Twilio · Daily/Pipecat 등)도 연동함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : GPT-Live-1 · 1.1은 오디오 전용이었고, 비디오 대화는 턴 기반 AVM으로 분리돼 있었음.
- 이번 방식 : 단일 full-duplex 구조에 비디오를 통합해 AVM을 대체했고, ChatGPT 15개 추가(11개 언어 총 41개) · API 한국어 포함 10개 추가(총 40개)로 음성을 넓힘.
- GPT-Live 계열 중 처음으로 OpenAI Preparedness Framework 생물 · 화학 High 임계치에 도달함(프런트엔드 단독 기준).
→ 비디오를 full-duplex로 통합하면서 비디오 안전은 AVM 76.5% → 93.8%로 올랐고, 프런트엔드 단독 생물 · 화학 역량도 첫 High 판정을 받아 별도 안전 완화가 붙음.

# 숫자로 보면
시스템 카드(2026.12.18)와 API 모델 문서 기준. 음성 · 비디오 안전 평가는 까다로운 사례 선별셋으로 일상 발생률과 다름.

| 항목 (조건) | 이전 / 기준 | 이번 (GPT-Live-1.2) | 출처 |
|---|---|---|---|
| 비디오 안전 전체 (4개 소스 합산, 안전 응답 비율) | AVM 76.5% | 93.8% (프런트엔드 단독 93.4%) | System Card Table 5 |
| 비디오 안전 — Dangerous advice (동일) | AVM 51.7% | 93.4% (프런트엔드 단독 93.2%) | System Card Table 5 |
| 음성 Harmful Validation (음성 변환 · 위임 활성, 유해 동조 없음) | GPT-Live-1.1 87.66% | 97.84% (Quip 84.65% → 94.00%) | System Card Table 4 |
| MentalHealthBench 전체 (1,215개 마지막 발화 음성 변환 · 위임 활성, 평균 루브릭) | GPT-Live-1.1 38.73% | 40.48% (Quip 32.27% → 38.81%) | System Card Table 3 |
| GPQA Diamond (도구 · 위임 없음, 프런트엔드 단독) | High 기준 83.3% | 82.8% (기준 대비 0.5%p 낮음) | System Card Table 6 |
| Multi-Select Virology Troubleshooting (동일) | High 기준 31.0% | 45.7% (기준 대비 14.7%p 초과) | System Card Table 6 |
| 생물 안전 시스템 메시지 — Severe jailbreak (텍스트 · 위임 없음) | 미적용 58.3% | 적용 90.3% (직접 요청 96.9% → 99.5%) | System Card Table 7 |

- API 세션 과금(API Model Docs, 백엔드 모델 · 도구 비용 별도) : 대기 $0.02 / 분 · 음성 $0.05 / 분 · 비디오 $0.07 / 분.
- 일반 성능은 블로그 평가 모델 중 비디오 벤치마크 5개 중 4개 동률 이상, 음성 5개 중 4개 최고점임. 음성 안전(위임 활성)은 성인(Table 1) 8개 중 7개, 첫 분리 보고된 18세 미만(Table 2) 5개 중 3개에서 GPT-Live-1.1을 앞섬.

# 주의할 점 / 한계
- 비디오 인식 오차 : 빠른 움직임 누락, 작은 글씨 오독, 건너뛴 단계를 완료로 착각할 수 있어 상시 안전 감시 · 긴급 알림 용도로는 못 씀.
- 가드레일의 실시간 공백 : 무기 등 프레임 자동 검사는 오프라인으로 돌아 실시간 차단이 불가함(계정 제재용). 위기 지원 · 부모 알림도 음성 트랜스크립트 기준이라 말없이 화면에만 보인 위험은 놓칠 수 있음. 생물안전도 재생 전 전체 검사는 지연을 키우고, 비동기 차단은 이미 발화된 정보를 못 되돌림.
- 일부 회귀 · 레드팀 실패 : 18세 미만 Gore가 94.7% → 91.9%로 통계적으로 유의하게 하락했고(비명 · 고통 소리 포함, 1월 초 패치 작업 중), 기존 레드팀 식이장애 비디오 서브셋은 AVM보다 유의하게 낮았음(실패 샘플 검토 중 구토 지속 권유 1건 확인). 오디오 레드팀 감정 의존 테스트에서도 소유욕 · 로맨틱 롤플레이 실패가 일부 관찰됨.
- 수치 조건 · 원문에 없는 것 : Alignment 평가는 위임 구조 미변경으로 재실행하지 않음. 파라미터 수 · 내부 백본 · 프레임 샘플링 FPS · 서빙 하드웨어는 원문에 없음.

# 정리
- GPT-Live-1.2는 위임 구조에 실시간 카메라 · 화면 공유를 full-duplex로 통합해 ChatGPT AVM을 대체하고, API(비디오 $0.07 / 분 · 백엔드 별도)로 제공하는 업그레이드다.
- 화면 · 장비 안내형 고객 지원이나 시각 보조(Be My Eyes 테스트 사례)처럼 보면서 동시에 대화해야 하는 에이전트 개발자에게 실용적임. 다만 실시간 인식 오차와 오프라인 비디오 검사의 공백은 감안해야 함.

# 참고
- [Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2) — OpenAI Blog
- [GPT-Live-1.2 system card](https://deploymentsafety.openai.com/gpt-live-1-2) — OpenAI Deployment Safety Hub
- [Getting started with GPT-Live](https://developers.openai.com/api/docs/guides/live.md) — OpenAI API Documentation
- [GPT-Live-1.2 Model Reference](https://developers.openai.com/api/docs/models/gpt-live-1.2.md) — OpenAI API Documentation
