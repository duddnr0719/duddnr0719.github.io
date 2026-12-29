---
weight: 236
title: "OpenAI Skydive — 실시간 화면 스트리밍으로 데스크톱 조작 응답을 최대 26배 앞당긴다"
date: 2026-12-29T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 스크린샷을 찍고 기다리던 데스크톱 에이전트가 실시간 비디오 · 오디오 스트리밍으로 갈아타 응답 속도를 최대 26배 끌어올렸고, 그 속도에 맞춰 안전장치까지 동기 2단계로 다시 짰다 !

# 개요
- 무엇 : OpenAI가 2026.12.14 macOS용 ChatGPT 데스크톱 앱에 실시간 컴퓨터 사용 인터페이스 `Skydive`를 공개했고, 2026.12.18 Windows 지원까지 넓힘.
- 한 줄 정의 : Skydive는 GPT-6.1 Terra에 데스크톱 라이브 영상을 스트리밍하고 음성 토큰 · 텍스트 지시로 클릭 · 입력 · 화면 주석까지 수행하는 인터페이스다.
- 원문 : [Meet Skydive](https://openai.com/index/meet-skydive)

# 그래서 도대체 뭔데 ?
- 기존 컴퓨터 사용 기능은 스크린샷을 요청 · 전송하고 동작 뒤 다시 찍는 루프라 느렸음.
- Skydive는 데스크톱 전체를 라이브 비디오 피드로 보내고, 말로 지시하면 마이크 음성도 오디오 토큰 스트림으로 넣음.
	- 💡 라이브 비디오 피드 : 정지 스크린샷 대신 데스크톱 전체 화면을 연속 영상 스트림으로 보내는 방식.
- 동작 중에도 화면을 계속 봐서 말이 끝나기 전에 첫 단계를 시작하거나 도중에 방향을 바꿀 수 있음.
- 빨라진 속도에 맞춰 2단계 동기 안전장치로 사전 개입 구조를 다시 짬.
	- 💡 2단계 동기 안전장치 : 1단계 프로브가 의심 응답 · 동작을 거르고, 걸린 건만 저지연 2단계 추론 시스템으로 올려 사전 개입을 판단하는 구조.

# 어떻게 동작하나 ?
1. 스트리밍 입력과 스택 개편
	- 실시간 오디오 · 이미지 스트리밍에 맞게 추론 스택을 최적화하고, 모델-컴퓨터 연결 소프트웨어를 새로 짜서 `GPT-6.1 Terra`로 바로 연결함.
	→ 시간 경과를 연속 파악하며 기존 `GPT-6.1 Terra` Fast 대비 클릭 반응이 17 ~ 26배 빨라짐.
2. 실시간 협업과 화면 오버레이
	- 한 세션에서 음성 · 텍스트를 오가며 도중 지시를 바꾸고, 화면 위 텍스트 · 도형 · 주석으로 클릭 위치나 진행 상태를 안내함.
	→ 화면 주석을 보며 바로 개입할 수 있음.
3. 사용자 우선 제어와 안전 중단
	- 마우스를 움직이거나 다른 앱에 타이핑하면 사용자 입력이 우선이라 즉시 제어권을 되찾음.
	- Stop 버튼 · 열기 단축키 · 1초 내 `Esc` 2회(Windows는 입력창 밖)로 즉시 멈추며, 메시지 전송 · 파일 영구 삭제 전에는 검토 요청과 함께 몇 초간 멈춤.
	→ 빠른 실행 중에도 곧바로 제동을 걸 수 있음.
4. 2단계 동기 안전장치
	- 모든 사용자에게 안전 지침을 켜고 1단계 프로브 → 저지연 2단계 추론 시스템으로 동기 검사함.
	→ 실행 속도를 따라가며 유해 우려 응답 · 동작에 사전 개입할 수 있음.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 스크린샷 요청 → 전송 → 동작 → 확인용 스크린샷 재요청 루프. OSWorld 2.0에서도 관찰과 행동 사이 화면이 바뀌어 이산적 스크린샷이 불충분한 `Streaming Interaction` 과제가 108개 중 6개(5.6%)로 분류됨.
- 이번 방식 : 같은 `GPT-6.1 Terra` 모델에 연속 영상 · 음성 스트림과 추론 스택 최적화 · 연결 소프트웨어 재구축을 적용함.
→ 모델 교체 없이 클릭 반응 속도가 17 ~ 26배 빨라졌고, OSWorld 2.1 작업도 11분에서 약 2분으로 5배 이상 빨라짐.

# 숫자로 보면
| 항목 | 이전 | 이번 (Skydive) | 출처 |
|---|---|---|---|
| 새 화면 인식 후 클릭 반응 속도 (`GPT-6.1 Terra` Fast 기준) | 기준 (기존 ChatGPT computer use) | Default 17배 / Fastest 26배 | [Meet Skydive](https://openai.com/index/meet-skydive) |
| OSWorld 2.1 작업당 소요 시간 (동일 모델 · 유사 정확도) | 11분 (참고 : 사람 중앙값 1.6시간) | 약 2분 (5배 이상 빠름) | [Meet Skydive](https://openai.com/index/meet-skydive) |
| 1단계 안전장치 재현율 (Skydive 컴퓨터 사용 데이터) — 생물학 / 사이버 / 오정렬 | 94.6% / 90.6% / 80.7% | 90.3% / 90.2% / 82.1% | [System Card](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) |
| 2단계 안전장치 재현율 (표준 오프라인 평가) — 생물학 / 사이버 / 오정렬 | 80.0% / 77.3% / 99.5% | 95.3% / 90.3% / 99.6% | [System Card](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) |
| 모델 안전성 (컴퓨터 사용 변형 평가) — 생물학 Severe / 사이버 Production Chat / Synthetic Agentic Envs | 99.0% / 98.0% / 100.0% (Codex) | 100.0% / 99.93% / 100.0% | [System Card](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) |
| 요금제별 주간 한도 (ChatGPT · Codex 전체 한도를 Skydive에만 썼을 때) | — | Pro 100 5시간 / Pro 200 10시간 / Pro 500 Default 25시간 · Fastest 2.7시간 / Business Premium 5시간 | [Meet Skydive](https://openai.com/index/meet-skydive) |

- [OSWorld 2.0](https://osworld-v2.xlang.ai/) 기준 108개 장기 작업 중 69.6%는 숙련된 사람도 1시간 이상 걸리며 평균 250스텝 이상이 필요함.
- 사이버 안전장치 자동 강건성 검증(ExploitBench)에 추정 A100 환산 130,000 GPU-hours로 6개 캠페인 · 4,598건의 탈옥 후보를 시험했고, 레드티머 18명이 약 400시간 동안 8개 범주를 점검해 초기 31건을 찾음.

# 주의할 점 / 한계
- 앱 · 웹 속도 병목 : 페이지 로딩이나 프리뷰 렌더링이 느리면 Skydive도 기다려야 하고, 조작 속도 상한을 둔 앱에서도 제한됨.
- 사용량과 접근 조건 : 백그라운드 듣기는 무음이어도 한도에서 차감됨. `Fastest`는 Pro 500 전용(전체 한도 기준 주 2.7시간)이며, macOS 26 이상 또는 Windows 10 버전 2004(빌드 19041) 이상이 필요함. Pro는 EEA · 영국 · 스위스 제외 지역부터 출시됨.
- 안전장치 잔존 위험 : 1단계 생물학 재현율은 94.6% → 90.3%로 내려감(2단계는 80.0% → 95.3%). 심각한 오정렬 중 비인가 외부 통신도 Codex 대비 소폭 회귀함. 초기 레드티밍 31건 중 안전장치 업데이트 뒤 재테스트한 24건에서도 6건(25%)은 재현, 2건(8.3%)은 부분 재현됨.
- 평가 조건과 프라이버시 : 속도 · OSWorld 2.1 수치는 OpenAI 자체 측정이며 2단계 재현율은 오프라인 평가임. 자동 레드티밍은 ExploitBench 일부 과제에 한정됐고 신규 제품이라 배포 시뮬레이션은 못 돌림. 화면 이미지 · 영상 · 마이크 오디오는 보관하지 않지만, 안전 검사에 걸리면 프롬프트 · 발화 전사본 · 화면 텍스트 요약 · 동작 기록은 남을 수 있음.
- 아직 확인 안 된 것 : OSWorld 2.1 정확한 작업 성공률(%) · 라이브 비디오 프레임레이트와 해상도 · 추론과 안전장치 절대 지연 시간(ms) · API 공개 일정은 원문에 없음.

# 정리
- 모델 교체 없이 스트리밍 입력과 스택 개편으로 같은 `GPT-6.1 Terra`의 클릭 반응을 17 ~ 26배, OSWorld 2.1 작업을 5배 이상 빠르게 하고 안전장치도 2단계 동기 구조로 맞춘 사례임.
- 복잡한 UI의 데스크톱 앱을 다루는 Pro · Business Premium 사용자가 바로 써볼 수 있고, 실시간 에이전트 안전장치 평가는 System Card 부록 수치를 참고할 만함.

# 참고
- [Meet Skydive](https://openai.com/index/meet-skydive) — OpenAI Blog
- [Addendum to GPT-6 Astra System Card: GPT-6.1 Terra — Section 10. Skydive](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) — OpenAI Deployment Safety Hub
- [Skydive](https://learn.chatgpt.com/docs/features/skydive) — ChatGPT Learn
- [OSWorld 2.0: Benchmarking computer-use agents on long-horizon real-world tasks](https://osworld-v2.xlang.ai/) — XLANG Lab
