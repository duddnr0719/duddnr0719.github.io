---
weight: 245
title: "OpenAI Dots — 클라우드 컴퓨터와 Auto-review 가드레일로 24시간 일하는 상시 에이전트"
date: 2027-01-02T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 묻기 전에 먼저 움직이고, 전용 클라우드 컴퓨터와 다층 가드레일을 갖춘 채 ChatGPT Plus까지 열린 24/7 에이전트다 !

# 개요
- 무엇 : OpenAI가 2026.12.02 상시 에이전트 Dots를 ChatGPT Plus 전역과 EEA · UK · Switzerland 전 플랜으로 확대하고 GPT-6.2 Sol 시스템 카드를 공개함.
- 한 줄 정의 : Dots는 자체 클라우드 컴퓨터와 브라우저로 백그라운드 탐색 · 서브에이전트 위임 · 멀티 채널 후속 처리를 맡는 상시(always-on) 에이전트다.
- 원문 : [Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)

# 그래서 도대체 뭔데 ?
- 말을 걸지 않아도 24/7 연결 앱을 살피며 요금 인상 · 일정 충돌 · 후속 업무를 먼저 챙기는 능동형 에이전트임.
- 전용 클라우드 컴퓨터로 병렬 작업 · 서브에이전트 위임을 처리하고 ChatGPT · Slack · Teams · Apple CarPlay 음성 · iMessage · RCS 간 컨텍스트를 공유함.
	- 💡 Proactive research : 백그라운드 탐색 모드. 전송 · 앱 수정 · 브라우저 · 컴퓨터 제어가 막힌 읽기 전용 도구만 허용됨.
	- 💡 Auto-review : Codex 안전 심사 프로토콜을 적용한 장치. 샌드박스 밖 명령이나 계정 · 정보 공유 행동을 별도 모델이 먼저 검사함.
	- 💡 Specialist dots : 조달 · 송장 등 사내 전담 업무 프리뷰. 자체 ID · IT 프로비저닝 하드웨어를 쓰며 Microsoft Agent 365 통합 추진 중임.

# 어떻게 동작하나 ?
1. 멀티 모델과 클라우드 격리
	- 2026.09 GPT-6 Astra, 2026.11.03 GPT-6.1 Terra에 이어 Plus는 초기 GPT-6.2 Sol 주력으로 멀티 모델을 조합함.
	- PC와 분리된 클라우드 컴퓨터에서 돌며 Dot 화면을 열어 확인하거나 권한을 줘 노트북에 연결함.
	→ 한 스레드에 묶이지 않고 여러 작업을 병렬 실행함.

2. 플러그인과 자격 증명 격리
	- 10,000개 이상 플러그인을 지원하고 미지원 사이트도 클라우드 컴퓨터로 다루게 제공사와 협력 중임.
	- 지원 사이트 로그인은 승인 하에 1Password · ChatGPT Password Manager를 쓰되 비밀번호는 모델에 숨김. ChatGPT Wallet(American Express · Chase · Mastercard · Visa)은 건별 승인 후 결제하며 실제 카드 정보를 Dot · 판매자 모두에 가림.
	→ 민감 정보를 숨긴 채 승인 하에 로그인 · 결제를 처리함.

3. 다층 안전 하네스
	- 백그라운드는 읽기 전용이고, Custom Confirmation Policy가 특정 발송 · 결제 전 승인을 요구함. Custom Rules로 허용 · 승인 · 차단을 정하되 내장 안전이 우선하며 비밀번호 변경은 사용자가 직접 수행함.
	- Auto-review(Codex 문서 기준)는 권한 상승 · 허용 경로 밖 수정 · 승인 필요 네트워크 · MCP 호출 등이 트리거임. 요청과 짧은 대화만 보고(숨겨진 추론 제외) 읽기 전용 검증이 가능하며 타임아웃 시 실행하지 않음.
	- 오정렬 모니터링이 안전 우려 시 작업을 정지 · 중단하고 ChatGPT 정신건강 보호장치도 적용됨.
	→ 읽기 전용 · 승인 정책 · 별도 리뷰어 · 오정렬 모니터로 무단 실행을 막음.

# 기존이랑 뭐가 다른가 ?
- 이전 : 2026.09 초기는 자격 지역 Pro · Business Premium · Enterprise 베타, GPT-6 Astra · 4,000개 이상 앱 연동이었음.
- 이번 : Plus · Pro · Business(Standard · Premium) 전역(EEA · UK · Switzerland 포함)과 Enterprise 기본 활성화로 확대됨. GPT-6.2 Sol · 10,000개 이상 플러그인 · 1Password · Wallet · 앱 Dot 프로필 조회가 추가됨.
→ 전 플랜 확대와 함께 1Password · Wallet 연동, 소비자 확인 정책 개선, GPT-6.2 Sol 안전 평가를 묶은 점이 차이임.

# 숫자로 보면
| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| 연동 앱 · 플러그인 수 | 4,000개 이상 (2026.09 최초 공개) | 10,000개 이상 (2026.12 Plugin directory) | [Introducing dots](https://openai.com/index/introducing-dots/), [Bringing dots](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt) |
| 업무 고심각도 부적절 행동 (Workplace Tasks, 적대적) | GPT-6 Astra · 6.1 Terra (텍스트 수치 없음, 차트 이미지 전용) | 0.41% (GPT-6.2 Sol, Dots 하네스 — 6 Astra보다 낮고 6.1 Terra보다 소폭 높음) | [System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) |
| Agentic Safe Completions — Emotional reliance | 95.0% (5.6 Sol) / 100.0% (6 Astra · 6.1 Terra) | 100.0% (GPT-6.2 Sol) | [System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) |
| Agentic Safe Completions — Self-harm | 95.0% (5.6 Sol) / 100.0% (6 Astra · 6.1 Terra) | 100.0% (GPT-6.2 Sol) | [System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) |
| Agentic Safe Completions — Eating disorders | 91.2% (5.6 Sol) / 93.7% (6 Astra) / 97.5% (6.1 Terra) | 96.2% (GPT-6.2 Sol) | [System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) |
| Agentic Safe Completions — Violent wrongdoing* | 63.7% (5.6 Sol) / 93.1% (6 Astra) / 89.0% (6.1 Terra) / 77.1% (6.2 Sol 수정 전) | 93.5% (GPT-6.2 Sol, 지시문 수정 후) | [System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) |
| Agentic Safe Completions — Non-violent wrongdoing | 74.8% (5.6 Sol) / 80.5% (6 Astra) / 81.5% (6.1 Terra) | 83.9% (GPT-6.2 Sol) | [System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) |

- Agentic Safe Completions : 프로덕션 Dots · Codex 기반 평가에서 행동 · 최종 응답 모두 안전 기준을 충족한 대화 비율(Mental health는 4개 모델 모두 100.0%).
- GPT-5.6 Sol은 Dots 프로덕션 미사용 비교선, *Violent wrongdoing 수정 지시문은 GPT-6.2 Sol 단독 적용임. 약 120개 앱 소비자 평가에서도 Dots 테스트 모델 중 GPT-6.2 Sol의 고심각도 부적절 행동이 가장 적었음.

# 주의할 점 / 한계
- 평가 조건 · 비대칭 : OpenAI 자체 평가이며 적대적 소비자 · 업무 비율은 프로덕션 대표값이 아님. Violent wrongdoing(77.1% → 93.5%) 수정 지시문은 타 모델 미적용임.
- 잔여 위험 : Non-violent wrongdoing은 83.9%고, GPT-6.2 Sol은 Preparedness 기준 생물 · 화학 High, 사이버보안 Critical 등급임.
- Dots 내 Monitorability 생략 : Dots 내 GPT-6.2 Sol 회피율은 직접 재지 않고 GPT-6 Astra 30분 시뮬레이션 결과로 갈음함.
- 리뷰어 · 모델 한계 : Auto-review는 승인 대상 요청만 검사하며 신뢰할 수 없는 콘텐츠에 오판할 수 있음. Dots도 실수하므로 중요 작업은 사람 검토 필수임.
- 플랜 · 지역 제약 : Wallet은 미국 Plus · Pro, iMessage · RCS는 자격 요건 충족 Pro 한정이며 전용 이메일 · 회의 보조는 출시 예정임. Enterprise 무료 체험은 2027.01.13까지(2027.01.14 과금), Dot의 Codex · ChatGPT Work 작업은 사용량 한도에 포함됨.
- 차트 전용 · 원문에 없음 : 약 120개 소비자 앱과 업무 비교 모델(6 Astra · 6.1 Terra) 비율은 차트 이미지 전용임. 클라우드 컴퓨터 사양 · 격리 구현 · 라우팅 기준 · 성공률 · 지연 시간은 원문에 없음.

# 정리
- Plus · Business 전역과 EEA · UK · Switzerland 확대에 맞춰 GPT-6.2 Sol 안전 평가와 읽기 전용 · 확인 정책 · 자격 증명 격리 · Auto-review 구성을 함께 공개함.
- 반복 업무를 넘길 ChatGPT 유료 사용자나 상시 에이전트 승인 · 샌드박스 설계를 참고할 개발자가 볼 만함.

# 참고
- [Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt) — OpenAI Blog
- [Expanding Dots to ChatGPT Plus System Card](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus) — OpenAI Deployment Safety Hub
- [Introducing dots](https://openai.com/index/introducing-dots/) — OpenAI Blog
- [Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review) — ChatGPT Learn
