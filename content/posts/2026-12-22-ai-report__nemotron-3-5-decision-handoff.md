---
weight: 230
title: "NVIDIA Nemotron 3.5 Decision 핸드오프 — LoRA 파인튜닝으로 코딩 에이전트 모델 전환 시점을 잡는다"
date: 2026-12-22T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 비싼 상위 모델로 코딩 에이전트를 끝까지 돌리지 말고, 방향이 잡힌 시점에 8.49B 결정 모델 신호로 하위 모델에 넘긴다 !

# 개요
- 무엇 : NVIDIA가 2026.12.17 Hugging Face 블로그에서 8.49B `Nemotron 3.5 Decision`의 핸드오프 LoRA 파인튜닝과 벤치마크를 공개함 (모델 2026.12.15 공개)
- 한 줄 정의 : Switchyard 안에서 상위 모델이 핵심 불확실성을 푼 시점을 1회 순전파로 잡아 하위로 넘기는 기법이다.
- 원문 : [Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents](https://huggingface.co/blog/nvidia/nemotron-decide-handoff)

# 그래서 도대체 뭔데 ?
- 상위(capable) 모델만 쓰면 API 비용이 크고, 하위(efficient) 모델만 쓰면 해결률이 떨어짐.
- 8.49B 결정 모델이 전환 시점을 판정하고 오픈소스 라우터 `NeMo Switchyard`가 요청을 하위로 넘김.
	- 💡 결정 모델 : 생성 없이 1회 순전파로 선택지 점수를 JSON으로 출력함. `Nemotron 3.5 Decision`은 Ministral 3 기반 양방향 어텐션 인코더(128K · 131,072 토큰).
	- 💡 모델 핸드오프 : 작업 도중 다른 모델로 넘기는 방식. 여기선 상위 → 하위 단방향 전환(전체 이력 · 툴 전달)을 씀.
	- 💡 Switchyard : Apache 2.0 Rust 코어(`libsy`) 기반 에이전트 라우팅 라이브러리.

# 어떻게 동작하나 ?
1. 런타임 단방향 핸드오프
	- 상위 모델 시작 뒤 핸드오프 전까지 매 툴 턴 Switchyard가 원본 작업 · 누적 툴 호출 · 결과 · 이전 `NOT_READY`를 전달함.
	- accuracy mode(상태 · 질문 1개 완전 양방향 어텐션)로 `READY` 점수가 임계값을 넘으면 전체 이력과 툴 권한을 하위로 넘겨 끝까지 실행함.
	→ Terminal-Bench 2.1 `fix-git`에서 상위가 `git reflog`로 누락 커밋을 찾고 하위가 머지 충돌을 풀어(2회 모두 해결) 회당 평균 API 비용 $0.22 → $0.08(65% 절감).

2. 교사 라벨링과 LoRA 파인튜닝
	- 1,338개 SWE-rebench 과제의 1,727개 궤적에서 교사 LLM이 최초 전환 턴을 지정함 (12턴 중 9턴이면 1 ~ 8턴 `NOT_READY` · 9 ~ 12턴 `READY`, 없으면 전부 `NOT_READY`).
	- 해당 턴 이력과 이전 `NOT_READY`만 담아 98,000건 이상을 만든 뒤 과제별 분할 · 길이 필터링 · 50% 균형화로 52,260건 학습셋을 구성함.
	- 기반 가중치 · 결정 헤드는 동결하고 어텐션 · 피드포워드에만 LoRA(rank 16 · alpha 32 · dropout 0 · 학습률 1e-5 · 글로벌 배치 32)를 학습함.
	→ 검증셋 13,367건 교사 일치율 76.00% → 86.95%(+10.9%p), `NOT_READY` → `READY` 오탐률 21.9% → 14.4%.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 쿼리 단위 라우팅은 작업 중반 전환이 불가함. `AgentBaton`(2026.10.25)은 하위 → 상위 전환이 대체로 상위 단독보다 정확도가 낮고 절감도 없거나 제한적이라 보고함. Plan-and-Execute도 DeepSWE 1.1 하위 단독 미만 · Terminal-Bench 2.1(1패스) 73.03%임.
- 이번 방식 : 상위 모델이 불확실성을 푼 뒤 하위로 한 번 넘기는 `AgentBaton` 전략에 LoRA 결정 모델을 결합함.
→ 기본 모델(프롬프트만)의 Terminal-Bench 2.1(임계값 0.5) 중앙 핸드오프를 6번째 → 10 · 11번째 툴 턴으로 늦춰 상위 탐색 시간을 확보함.

# 숫자로 보면

벤치마크마다 다른 공급자의 상위 · 하위 쌍을 전략 간 고정했으며, 비용은 코딩 모델(actor) API 기준임.

| 항목 (벤치마크 · 조건) | 이전 (비교군) | 이번 (파인튜닝 핸드오프) | 출처 |
|---|---|---|---|
| 검증셋 교사 일치율 (13,367건) | 76.00% (Base, Macro F1 0.748) | 86.95% (LoRA, Macro F1 0.859) | HF Blog |
| 검증셋 `NOT_READY` → `READY` 오탐률 (13,367건 중) | 21.9% (Base) | 14.4% (LoRA) | HF Blog |
| Terminal-Bench 2.1 해결률 (89과제, 2패스, 임계값 0.5) | 77.53% (상위) / 74.16% (Base) | 78.65% (평균 70/89, 동등 수준) | HF Blog |
| Terminal-Bench 2.1 패스당 actor 비용 | $51.58 (상위) / $23.28 (Base) | $28.79 (상위 대비 44.2% 절감) | HF Blog |
| DeepSWE 1.1 해결률 (113과제, 3패스, 임계값 0.9) | 69.03% (상위) | 66.08% (-2.95%p) | HF Blog |
| DeepSWE 1.1 패스당 actor 비용 (임계값 0.9) | $101.16 (상위) | $61.69 (39.0% 절감, 하위 요청 72.9% · 비용 비중 15.4%) | HF Blog |

| DeepSWE 1.1 임계값 변화 (파인튜닝 핸드오프) | 임계값 0.5 | 임계값 0.9 | 출처 |
|---|---|---|---|
| 중앙 핸드오프 시점 | 12번째 툴 턴 | 20번째 툴 턴 | HF Blog |
| 결정 모델 실행당 평균 호출 · 입력 토큰 | 12.1회 · 261,000 토큰 | 22.3회 · 733,000 토큰 (입력 약 3배) | HF Blog |

- 기반 모델(NVFP4 · throughput mode, 모델 카드)은 Artificial Analysis Decision Index v2.1 66점(DeepInfra) · Hugging Face Decision Index 0.4.1 Full score 56.53점(RTX PRO 6000 1장)이며 BF16 성능이 아님.

# 주의할 점 / 한계
- **내부 가중치 차이** : 벤치마크 LoRA는 내부 버전 학습본이라 공개 모델과 기반 가중치가 다름.
- **결정 모델 비용 미포함 & 재읽기 부하** : 44.2% · 39.0% 절감은 actor API 기준임. 핸드오프 전 매 툴 턴 누적 이력을 다시 읽어 DeepSWE 1.1(0.9)은 실행당 평균 733,000 입력 토큰이 듦.
- **단방향 리스크 & 임계값 튜닝** : 조기 `READY`는 못 되돌림. DeepSWE 1.1(0.6)은 하위 요청 83.7%로 해결률은 하위 단독 수준이나 비용은 하위 단독의 2배 이상임. `READY` 점수는 미보정이라 워크로드 · 모델 쌍별 튜닝이 필요함.
- **교사 한계 & Switchyard 성숙도** : 교사 LLM도 사후 추정이라 NVIDIA는 실행 결과 기반 강화학습(RL)을 연구 중임. Switchyard는 Pre-1.0(`switchyard-libsy` Beta · `switchyard-server` 데모 전용)이며 LiteLLM 예제는 분류기 중간 호출을 지원하지 않음.
- **아직 확인 안 된 것** : 상위 · 하위 모델명, 교사 LLM 이름, 결정 모델 비용 포함 순절감률은 원문에 없음.

# 정리
- 8.49B 결정 모델 LoRA로 상위 단독 대비 actor API 비용을 39.0% ~ 44.2% 줄이고 해결률 차이를 동등 수준 ~ -2.95%p로 유지함.
- OpenMDW 1.1 가중치(BF16 약 17GB · Ampere 이상, NVFP4는 Blackwell 권장)와 Apache 2.0 Switchyard가 공개돼, 코딩 에이전트 비용을 줄이려는 팀이 임계값 튜닝을 전제로 검토할 만함.

# 참고
- [Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents](https://huggingface.co/blog/nvidia/nemotron-decide-handoff) — Hugging Face Blog (NVIDIA)
- [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) — Hugging Face Model Card
- [NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) — GitHub
- [AgentBaton: Efficient Model Collaboration in Agentic Tasks](https://arxiv.org/abs/2610.35959) — arXiv
