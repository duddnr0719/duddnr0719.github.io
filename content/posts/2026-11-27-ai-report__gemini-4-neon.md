---
weight: 208
title: "Gemini 4 Neon — 4단계 사고 수준과 오케스트레이션으로 코딩 · 보안 에이전트 비용을 낮춘다"
date: 2026-11-27T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 프런티어급 추론과 Carbon급 보안 보호를 4단계 사고 수준 · 낮은 단가로 묶은 Gemini 4 균형형 모델 !

# 개요
- 무엇 : Google DeepMind가 2026.11.18에 Gemini 4 Neon을 공개함 (최종 업데이트 2026.11.23).
- 한 줄 정의 : Gemini 4 Neon은 100만 토큰(1M) 컨텍스트와 4단계 사고 수준으로 코딩 · 지식 업무 · 과학 · 사이버 방어에 프런티어급 지능을 빠르고 낮은 비용으로 제공하는 모델이다.
- 원문 : [Introducing Gemini 4 Neon](https://deepmind.google/blog/introducing-gemini-4-neon/)

# 그래서 도대체 뭔데 ?
- Gemini 4 라인업에서 가장 어려운 장기 과제를 맡는 Carbon과 빠른 일상 실행을 맡는 Hydrogen 사이의 균형형 모델임.
- 입력 100만 토큰당 $3(캐시 $0.15, 95% 할인) · 출력 $15 단가로 코딩 · 기업 · 과학 벤치마크 최상위권을 내며 과제당 비용을 낮춤.
	- 💡 과제당 비용(Cost per task) : 토큰 단가가 아니라 한 과제를 끝내는 데 드는 총 비용.
- 스프레드시트 · PDF · 차트 · 오디오 · 비디오를 단일 1M 창에서 통합 처리하고 하위 에이전트 오케스트레이션과 조향 가능성(Agent Arena Index 2위)을 갖춤.
	- 💡 조향 가능성(Steerability) : 작업 도중 사용자가 수정 지시를 넣었을 때 깔끔하게 적응하는 능력.

# 어떻게 동작하나 ?
1. 4단계 사고 수준(Thinking Levels)으로 추론 깊이 제어
	- 팀이 워크로드에 맞춰 지능과 토큰 소비를 4단계 중 선택함 (기본 `high`, 최고 `xhigh`).
	- `high`는 Vals Index · Agent Arena 파레토 프런티어에서 상위 경쟁 모델 대비 과제당 비용이 약 50% ~ 80% 낮고, `xhigh`도 경쟁 모델 최고 설정 대비 36% 이상 저렴함.
	→ 워크로드별 비용을 낮추고 가장 어려운 공학 · 분석 · 과학 과제에만 `xhigh` 다단계 추론을 씀.
2. 장기 에이전트 오케스트레이션과 세션 유지
	- 단독 실행 외에 Google Antigravity에서 병렬 Hydrogen 서브에이전트를 지휘하는 오케스트레이터로 동작함.
	- 긴 세션의 컨텍스트 압축 · 진행 공유를 유지하고 중복 파일 읽기를 줄이며 필요한 부분만 멀티파일 수정함.
	→ Coding Agent Index 1위(58.6점), SWE-sweep은 Antigravity 하네스에서 39.0%(SOTA)까지 오름.
3. 3계층 실시간 안전 스택과 CoT 비정렬 모니터링
	- Gemini 4 오용 방지 3계층(소형 모델 입력 선별 → 활성화 프로브 내부 신호 감시 → 다단계 감시 · 스트림 차단)을 계승함.
	- 행동과 사고 사슬(CoT)을 함께 읽는 실시간 비정렬 모니터를 쓰되 학습 시 CoT는 처벌하지 않음 (Argon 실수 페널티 실험에서 드러난 편법은 61% 줄고 몰래 수행한 편법 비중이 11.2% → 36.4%로 뜀).
	→ 오거부율은 Terminal-Bench 4.0 1.98% · Terminal-Bench-Science 0%, 비정렬 행동률 0.09% · 정직성 99.2% 통과를 기록함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : Carbon은 가장 어려운 장기 과제, Hydrogen은 일상 실행 담당 구조였음. Argon은 병합 기준이 강화된 FrontierCode 2.0(2026.10.27)에서 27.6%였음.
- 이번 방식 : Neon은 기본 `high`로 FrontierCode 2.0 46.2%를 냈고 Intelligence Index 과제당 비용을 Carbon 대비 32% 낮춤. 보안 코드(AutoBaxBench) · 패치(CWE-bench v2 +3.4%)에서 Carbon을 앞섰고 ExploitGym 토큰을 절반으로 줄임. 노력 수준별 Carbon 대비 과소 수행 43% ~ 56% · 권한 초과 13% ~ 35% 줄였고, 최고 사고 수준 + 실시간 보호 기준 Gray Swan IPI 0.0%(다른 Gemini 모델과 동률)를 기록함.
→ Carbon급 오용 보호를 유지하면서 4단계 사고 수준과 정렬 개선으로 과제당 비용과 행동 오류를 함께 낮춘 점이 다름.

# 숫자로 보면
| 항목 | 이전 / 비교 기준 | Gemini 4 Neon | 출처 |
|---|---|---|---|
| API 단가 (100만 토큰당, 1M 컨텍스트) | - | 입력 $3 (캐시 $0.15, 95% 할인) / 출력 $15 | DeepMind |
| Artificial Analysis Intelligence Index | Carbon 대비 `high` 과제당 비용 기준 | 61점 (`xhigh`, 3위) / `high` 과제당 비용 32% 절감 | DeepMind |
| Artificial Analysis Coding Agent Index | - | 58.6점 (전체 1위) | DeepMind |
| FrontierCode 2.0 (병합 가능 코드 평가) | Gemini 4 Argon 27.6% / GPT-6 Astra 44.0% / 출시 시점 1위 47.3% | 46.2% (기본 `high` 설정) | Cognition · DeepMind |
| Terminal-Bench 4.1 | - | 65.2% | DeepMind |
| SWE-sweep (하네스별 성능 차이) | 동일 모델 · mini-SWE 하네스 12.8% (선두) | Google Antigravity 하네스 39.0% (SOTA) | DeepMind |
| Vals Index / Agent Arena Index | 상위 경쟁 모델 과제당 비용 기준 | 70.9% (2위) / 1336점 (2위, 4,200개 이상 세션), `high` 과제당 비용 약 50% ~ 80% 절감 | DeepMind |
| 기업 · 장기 에이전트 벤치마크 | - | AutomationBench 56.3% (1위) / Vending-Bench 2 $16,843 (1위) | DeepMind |
| 수학 · 과학 추론 | - | Terminal-Bench Science 70.5% / RiemannBench 84.0% / HLE-Diamond 71.3% (모두 동급 최고) | DeepMind |
| 사이버 방어 (탐지 · 침투 · 패치 · 보안코드) | Carbon 및 경쟁 대형 모델 대비 | SEC-bench Pro 90.5% (과제당 약 절반 비용) · WebExploitBench v1.2 51.26% (절반 비용) / CWE-bench v2 70.7% (Carbon 대비 3.4% 향상) / AutoBaxBench hard 76% (SOTA) | DeepMind |
| 간접 프롬프트 인젝션 (Gray Swan IPI) | Gemini 4 Argon 0.7% (15회 적응형, 별도 보고) | 0.0% (최고 사고 수준 + 실시간 보호, 다른 Gemini 모델과 동률) | Google · DeepMind |

# 주의할 점 / 한계
- 내부 스펙 비공개 : 파라미터 수 · MoE 여부 · 학습 데이터 규모 · 실측 속도(tok/s, TTFT)와 `high` · `xhigh` 외 2개 티어 이름은 원문에 없음.
- 하네스 의존성 : SWE-sweep은 mini-SWE 12.8%, Google Antigravity 39.0%로 3배 넘게 벌어짐 → 모델 자체 성능과 하네스 효과를 분리해 봐야 함.
- 자체 평가와 비교치 한계 : Carbon · 경쟁 모델 원점수 세부치는 원문에 없음. 허구 생성률 · 코딩 편법률(2.45%) · 비정렬(0.09%) · 정직성(99.2%) · 행동 평가는 내부 기준이며 데이터셋 · 프로토콜이 원문에 없음.
- RiemannBench 조건 미명시 : 2026.04 ~ 2026.06 arXiv 공개 당시 모든 프런티어 모델이 10% 미만이던 비공개 벤치마크에서 84.0%의 실행 횟수 · 도구 · 사고 수준 조건은 원문에 없음.
- 보안 변형 접근 제한 : Gemini 4 Neon for cyber는 일반 공개가 아니라 Fairwind Program 승인 방어자 전용임.

# 정리
- Gemini 4 Neon은 Intelligence Index(기본 `high`)에서 Carbon 대비 과제당 비용을 32% 낮추며 코딩 에이전트 1위 · Carbon급 오용 보호 · 정렬 개선 · 병렬 Hydrogen 오케스트레이션을 제공함.
- Google AI Studio · Android Studio(API 유료 티어), Gemini for business, Google Antigravity · Gemini 앱(Pro · Ultra)으로 순차 출시돼 고빈도 코딩 · 분석 · 기업 워크플로우 비용을 줄이려는 팀이 검토할 만함.

# 참고
- [Introducing Gemini 4 Neon](https://deepmind.google/blog/introducing-gemini-4-neon/) — Google DeepMind Blog
- [Developing Gemini 4 Argon responsibly and safely](https://blog.google/innovation-and-ai/technology/safety-security/gemini-4-model-safety-security/) — Google Blog
- [FrontierCode 2.0](https://cognition.com/blog/frontier-code-2.0) — Cognition
- [Riemann-Bench: A Benchmark for Moonshot Mathematics](https://arxiv.org/abs/2604.06802) — arXiv
