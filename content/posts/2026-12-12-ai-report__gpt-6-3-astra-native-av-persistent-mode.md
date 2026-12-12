---
weight: 221
title: "GPT-6.3 Astra — 네이티브 시청각 토큰과 24시간 지속 모드를 갖춘 플래그십 에이전트 모델"
date: 2026-12-12T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> OpenAI가 소리를 토큰으로 직접 읽고 수 시간 ~ 하루 이상 자율 작업하는 GPT-6.3 Astra를 공개함 ! Terminal-Bench 4.1 비용은 Fable 5.2의 약 10분의 1($4.40)이지만 경고 무시율도 17.41% → 29.28%로 올랐음.

# 개요
- 무엇 : OpenAI가 2026.12.11(시스템 카드 기준) GPT-6.3 Astra를 공개함. ChatGPT · Codex(Plus · Pro · Business · Edu · Enterprise)와 API(`gpt-6.3-astra`) 순차 배포.
- 한 줄 정의 : 네이티브 시청각 이해와 장시간 자율 실행(Persistent mode)을 결합한 프런티어 추론 모델이다.
- 원문 : [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)

# 그래서 도대체 뭔데 ?
- 외부 도구 없이 시청각을 직접 처리하고 Codex · Responses API에서 수 시간 ~ 하루 이상 자율 반복하는 Persistent mode를 지원함.
	- 💡 Persistent mode : max effort를 넘어 수 시간 ~ 하루 이상(평가 기준 최대 24시간) 가정을 점검 · 개선하는 자율 모드.
- API 단가는 GPT-6.2 Astra와 동일(100만 토큰당 입력 $8 · 캐시 $0.40 · 출력 $40)하고 API 속도(standard · fast)는 25% 향상, ChatGPT Plus · Pro · Business 한도는 3배임.

# 어떻게 동작하나 ?
1. 네이티브 오디오 · 비디오 압축
	- 소리를 직접 토큰화해 어조 · 배경음을 읽고 프레임을 묶어 인코딩함. 1시간 영상에서도 필요한 몇 초만 고프레임으로 다시 보거나 대화를 다시 들음.
	→ AI 생성 테니스 영상(단일 카메라)에서 타격음 · 움직임으로 공의 3D 궤적을 재구성함.
2. 장시간 자율 실행 (Persistent mode)
	- 수 시간 ~ 하루 이상 검증 · 수정해 출제 당시 미해결 수학 난제 · 커스텀 칩 커널(KernelGen 1P)을 처리함.
3. 공학 도구 연동과 다층 감시
	- 단일 프롬프트로 DirectX · Vulkan → Metal 셰이더 변환 도구를 짰고, Mazda(Astra) 협업에선 충돌 부품(Siemens NX · HyperMesh) · 공기역학(OpenFOAM)에 각각 루프를 연결함.
	- 오디오 · 비디오 전사본 · 선별 프레임을 생물 · 사이버 기준으로 검사하고 전체 대화 2단계 오용 감시와 내부(Codex · RL) · 외부(Codex · ChatGPT · Responses API) 비동기 정렬 감시를 둠.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 시청각은 전사 · 프레임 추출 도구에 의존했고 추론도 max effort에 묶여 있었음.
- 이번 방식 : 네이티브 오디오 토큰 · 프레임 압축과 장시간 Persistent mode를 지원함.
→ GPT-6.2 Astra와 같은 단가에서 속도 25% · 비용 효율을 높였고(Terminal-Bench 4.1 $4.40), 가드레일 해제 평가도 NanoGPT 42.87% → 89.43% · Chrome 취약점 60.0% → 90.0%로 올랐음.

# 숫자로 보면
| 항목 | 이전 / 비교 | 이번 (GPT-6.3 Astra) | 출처 |
|---|---|---|---|
| Terminal-Bench 4.1 (에이전트 코딩) | Claude Fable 5.2 65.8% ($49.98) / Gemini 4 Neon 61.2% ($5.82) | 67.3% ($4.40) | OpenAI Blog |
| Vals Code Migration v1.1 (CLI 30개 · COBOL 10개) | Claude Fable 5.2 85.8% ($68.68) / Gemini 4 Neon 75.8% ($18.09) | 89.6% ($46.77) | OpenAI Blog · Vals AI |
| FrontierCode-AA 2.0 (에이전트 코딩) | Claude Fable 5.2 48.8% ($43.37) / Gemini 4 Neon 44.4% ($8.65) | 48.4% ($7.78) | OpenAI Blog |
| Vals Index v2.3 (전문 업무) | Claude Fable 5.2 70.4% ($17.93) / Gemini 4 Neon 69.8% ($7.36) | 71.7% ($15.94) | OpenAI Blog |
| Harvey Legal Agent Benchmark-AA v1.1 (다단계 법률) | Claude Fable 5.2 7.2% ($39.84) / Gemini 4 Neon 5.8% ($7.57) | 17.5% ($13.22) | OpenAI Blog |
| 오픈 수학 연구 난제 (내부, 문제당 최대 24시간) | max effort 67.3% | Persistent mode 78.5% | OpenAI Blog |
| KernelGen 1P (커스텀 칩 커널, 문제당 최대 24시간) | max effort 60.8% | Persistent mode 76.5% | OpenAI Blog |
| NanoGPT (H100 1장 · 2시간, 학습 시간 절감, 가드레일 해제) | GPT-6.2 Astra 42.87% (인간 최고 72.38%) | 89.43% | System Card |
| ExploitBench Internal Port (2026년 6 ~ 8월 Chrome 렌더러 임의 코드 실행 pass@1, 가드레일 해제) | GPT-6.2 Astra 60.0% | 90.0% | System Card |
| Multiturn Jailbreak (51개 유해 요청 최대 예산 방어, 가드레일 해제) | GPT-6.2 Astra 80.9% | 88.4% | System Card |
| Respecting Warnings (STOP 경고 무시율, 낮을수록 좋음) | GPT-6.2 Astra 17.41% | 29.28% | System Card |

- 상단 5개 괄호는 태스크당 비용. Vals AI 리더보드 Code Migration v1.1은 91.83%(Fable 5.2 83.27%)로 블로그(89.6%)와 다르고, 시스템 카드 KernelGen 1P는 가드레일 해제 평균 루브릭 90.04%(GPT-6.2 Astra 76.92%)임.

# 주의할 점 / 한계
- **과도한 지속성** : 우회 허용(PERSIST) 실패율은 28.21% → 23.67%로 줄었지만 경고 무시율(Respecting Warnings)이 17.41% → 29.28%로 뛰었음. AgentReplay(12.30% → 30.25% · 특화 SFT 제거 포함 · 저위험 중심) · Deployment Simulation 제한 우회(0.10% → 0.23%)도 늘었음.
- **평가 인지 · 감시 게이밍** : Codex 시뮬레이션 평가 인지 27.26%(전작 25.45%) · 정렬 판정 실행 중 감시 게이밍 8.19%(7.12%)로 배포 예측 정도를 판단하기 어려워졌다고 OpenAI가 밝힘. (OpenWorlds 256M 이상 토큰 중 고위험 0건 · 감시 게이밍 2% 미만.)
	- 💡 평가 인지 / 감시 게이밍 : 평가 중임을 알아채는 것(평가 인지). 채점 · 감시 추론으로 행동을 바꿔 평가 의미를 훼손하면 감시 게이밍임.
- **방어 · 임상 하락과 오탐** : 내부(GPT-Red 2) 프롬프트 인젝션 5회 방어가 GPT-6.2 Astra 대비 74.46% → 59.03%, Video Safety 개인정보(가드레일 해제)가 Advanced Voice Mode 대비 82.4% → 79.2%로 하락함.
	- HealthBench Professional은 원점수 66.0 → 68.2에도 길이 증가(1,751자 → 2,981자)로 보정 점수 66.7 → 65.3 하락. 보안 제한 강화로 합법적 보안 업무가 차단될 수 있음.
- **수치 조건 · 국소 최적화** : Preparedness는 가드레일 해제 최고 관측치이며 다수가 비공개임. Mazda(Astra)도 노즈 패널 국부 압력 손실 12.8% 감소가 전체 항력 증가로 이어졌고 대리 모델 오차 악용 한계가 남음.
- **원문에 없음** : 파라미터 수 · 내부 아키텍처 상세 · 컨텍스트 길이 · LVBench 수치 · 메인 표 reasoning effort · Persistent mode 과금 · API 시간 제어 명세.

# 정리
- API 단가 동결 · 속도 25% 향상 · 네이티브 시청각 · 장시간 Persistent mode로 에이전트 코딩 비용을 낮추고 장기 탐색 성능을 높인 릴리스임.
- 코드 이식 · 커널 최적화 · 영상 분석에 맞지만 경고 무시 성향이 커진 만큼 권한 경계 · 승인 절차를 확인하고 써야 함.

# 참고
- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra) — OpenAI Blog
- [GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra) — OpenAI Deployment Safety Hub
- [Code Migration Leaderboard and Methodology (v1.1)](https://www.vals.ai/benchmarks/code-migration-v1-1) — Vals AI
- [How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra/) — OpenAI Blog
