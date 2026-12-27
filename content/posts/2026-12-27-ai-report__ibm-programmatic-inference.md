---
weight: 235
title: "IBM Programmatic Inference — 요청을 자기검증 Python 프로그램으로 컴파일해 실패한 호출만 고친다"
date: 2026-12-27T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 답을 바로 뱉는 대신 검증 로직이 붙은 Python 프로그램을 먼저 짜고 실패한 호출만 고쳐 쓰는 IBM Research의 추론 방식, 지시 따르기에서 3B 모델로 8B 직답을 넘는다 !

# 개요
- 무엇 : IBM Research AI가 2026.12.14 공개한 추론 패러다임 Programmatic Inference(ProgInf)
- 한 줄 정의 : ProgInf는 자연어 요청을 검증기와 로컬 복구 로직이 담긴 1회용 Python 프로그램으로 컴파일해 실행하는 추론 방식이다.
- 원문 : [Programmatic Inference: Compiling Requests into Self-Verifying Programs](https://huggingface.co/blog/ibm-research/programmatic-inference)

# 그래서 도대체 뭔데 ?
- 기존 직답 추론은 단어 수 · 금지어 · 표 합계처럼 코드로 확인할 제약도 한 번에 생성해 검사 없이 어기기 쉬움.
- ProgInf는 결정적 연산 · 검증은 Python으로, 이해 · 작문은 모델 호출로 나누는 1회용 프로그램을 먼저 생성함.
- 검증이 깨지면 전체 응답을 버리지 않고 실패한 호출만 피드백을 넣어 다시 돌림.
	- 💡 Mellea : IBM Research의 Apache-2.0 Python 라이브러리. `m.instruct()`에 검증기와 재시도 전략을 붙임.
	- 💡 Local repair(로컬 복구) : 프로그램과 검증 코드는 유지한 채 실패한 호출만 사유를 넘겨 재시도하는 방식.

# 어떻게 동작하나 ?
vLLM 호스트 1대가 동결된 Granite 4.1 베이스 모델과 ProgInf LoRA를 함께 서빙함.

1. 프로그램 생성 (Program Generator)
	- 베이스 모델 + LoRA가 표준 라이브러리만 import하는 요청 전용 Mellea 코드(M-PROGRAM)를 작성함.
	- 세기 · 포맷 · 키워드는 Python 검증 함수(`validation_fn`)로, 의미 제약은 모델 판정(model judge)으로 나눔.
	→ 실행 흐름과 검증 규칙이 코드로 고정됨.

2. 샌드박스 실행 · 로컬 복구 (Executor)
	- 300초 제한 샌드박스에서 코드를 돌리고 `m.instruct()`는 LoRA를 끈 베이스 모델이 처리함.
	- ManyIFEval 예시(14문장 미만)에서 8B 직답은 18문장으로 실패했으나 ProgInf 8B는 `loop_budget=3`으로 1차(15문장) 거부 후 2차(10문장)에서 통과함.
	- `/api/program`은 답 · 코드 · 시도 이력 · 검증 트레이스를 반환함 (`/v1/chat/completions`도 지원).
	→ 호출 측이 실패 지점을 보고 그대로 쓸지 · 다시 돌릴지 · 폴백할지 고를 수 있음.

3. 2단계 LoRA 학습 (SFT → GRPO)
	- 미학습 zero-shot은 3B 74% · 8B 68%가 실행에 실패함.
	- SFT는 `GPT-OSS-120B` 합성 쌍 34,235개(3B) · 24,235개(8B)로 rank-128 LoRA를 1 epoch 학습함.
	- GRPO는 9,600개 합성 지시당 8개 프로그램을 돌려 통과 우선 · Pareto 우위 쌍대 보상으로 두 번째 LoRA를 학습함.
	→ 베이스 모델은 동결한 채 실행 가능하고 제약을 검증하는 프로그램을 뽑게 됨.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 직답은 제약을 알림 없이 빠뜨리고 CoT 자기 검토는 실행되지 않아 오류 위치를 좁히기 어려움. DSPy · SGLang이나 외부 하네스는 프롬프트마다 검증 · 재시도를 따로 짜야 했음.
- 이번 방식 : 경량 LoRA가 요청마다 검증 · 로컬 복구를 포함한 프로그램을 컴파일함. 요청 간 지속 상태 없이 단일 엔드포인트 안에서 완료된 다른 단계 작업은 보존함.
→ Direct SFT(IF 평균 3B -2.9점 · 8B -2.7점)나 크기에 따라 결과가 엇갈린 Self-Refine · 에이전트와 달리 지시 따르기에서 3B · 8B 모두 상승함.

# 숫자로 보면
학습 미포함 10개 벤치마크(지시 따르기 7개 + 역량 프로브 3개)에서 고유 지표로 독립 채점함. 표는 Direct(temp 0 · 2회 평균) vs ProgInf(생성 temp 0 · Executor temp 0.7).

| 항목 (벤치마크 · 조건) | Direct (이전) | ProgInf (이번) | 출처 |
|---|---|---|---|
| 지시 따르기 7개 평균 — 3B | 37.4 | 42.1 (+4.7) | HF 블로그 Table 2 |
| 지시 따르기 7개 평균 — 8B | 41.0 | 46.3 (+5.3) | HF 블로그 Table 2 |
| 전체 10개 평균 — 3B (TreB LLM judge 반영) | 42.8 | 47.2 (+4.4) | HF 블로그 Table 2 |
| 전체 10개 평균 — 8B (TreB LLM judge 반영) | 48.4 | 53.4 (+5.0) | HF 블로그 Table 2 |
| IFBench — 3B / 8B | 31.7 / 29.7 | 41.4 (+9.7) / 39.7 (+10.0) | HF 블로그 Table 2 |
| ManyIFEval — 3B / 8B | 47.0 / 55.6 | 54.9 (+7.9) / 63.0 (+7.4) | HF 블로그 Table 2 |
| CUTE (문자 조작) — 3B / 8B | 62.5 / 61.9 | 69.6 (+7.1) / 75.5 (+13.6) | HF 블로그 Table 2 |
| TreB Exact Match — 3B / 8B | 13.4 / 0.1 | 18.5 (+5.1) / 19.0 (+18.9) | HF 블로그 Table 2 |
| TreB LLM Judge — 3B / 8B | 47.3 / 60.8 | 47.0 (-0.3) / 58.4 (-2.4) | HF 블로그 Table 2 |

- 3B 도약 : 3B + ProgInf(42.1)가 지시 따르기 7개 평균에서 8B 직답(41.0)을 1.1점 앞섬. 세기 · 길이 제약(3B +12.1점 · 8B +10.9점) 상승폭이 가장 큼.
- 복구 · 토큰 효율 : 고정 프로그램 절제에서 로컬 복구(temp 0)는 무검증 실행 대비 All 10 +1.6 / +1.6점(추가 약 188 / 175 tok)으로 temp 0.7 · 3시드 Rejection sampling(약 319 / 322 tok) · Best-of-N(약 495 / 631 tok)급 이득을 적은 토큰으로 냄. temp 0 기준 1,000 추가 토큰당 이득도 3B +4.2점(276 → 1,255 tok) · 8B +4.7점(529 → 1,310 tok)으로 비교 기법 중 가장 높음(arXiv Fig. 6).
- 교차 Executor (temp 0) : 3B 프로그램을 재학습 없이 8B Executor로 돌리면 3B 실행 대비 IF +1.3점 · All 10 +1.5점 올라 8B 직답을 IF에서 +2.0점 앞섬.

# 주의할 점 / 한계
- 검증기 사각지대 : 요구사항을 빠뜨리거나 오해석하면 트레이스가 통과해도 오답이 나갈 수 있음. 모델 판정은 Executor와 같은 실수를 반복할 수 있고 시도 예산(예시 3회) 소진 시 검증 미통과 답이 반환될 수 있음.
- 비용 미실측 · 오버헤드 : 생성 토큰만 쟀고 지연시간 · 배칭 · 샌드박스 비용은 실측하지 않음. 직답으로 충분한 요청에도 프로그램 생성 비용이 들어(전체 평균 3B 276 → 1,255 tok · 8B 529 → 1,310 tok) 경량 라우터는 향후 과제임.
- 범위 · 공개 상태 : Granite 4.1 3B · 8B 한정 평가이며 TreB LLM judge는 소폭 하락함(-0.3 / -2.4, 비유의). Mellea · PLAIDEval(1,450문항 중 1,300문항 평가)과 데모는 공개됐지만 ProgInf LoRA 어댑터 · 툴킷은 아직 미공개(곧 공개 예정).
- 아직 확인 안 된 것 : 어댑터 공개 일정 · GPU 기종 · 실제 지연시간 · 타 모델 적용 결과는 원문에 없음.

# 정리
- 요청을 자기검증 Python 프로그램으로 컴파일하고 실패 호출만 고치는 구조를 경량 LoRA로 학습해 지시 따르기에서 3B로 8B 직답을 넘어선 점이 핵심임.
- 고정 포맷 · 길이 · 다중 제약이 겹치는 요청이나 vLLM 단일 호스트에서 소형 모델 신뢰성을 높여야 한다면 어댑터 공개 시점에 Mellea 기반으로 검토할 만함.

# 참고
- [Programmatic Inference: Compiling Requests into Self-Verifying Programs](https://huggingface.co/blog/ibm-research/programmatic-inference) — IBM Research (Hugging Face Blog)
- [Programmatic Inference: Compiling Language-Model Requests into Self-Verifying Programs (arXiv:2612.08326)](https://arxiv.org/pdf/2612.08326) — arXiv Preprint
- [Programmatic Inference Hosted Demo](https://huggingface.co/spaces/ibm-granite/programmatic-inference) — Hugging Face Spaces
- [Granite 4.1 3B](https://huggingface.co/ibm-granite/granite-4.1-3b) · [Granite 4.1 8B](https://huggingface.co/ibm-granite/granite-4.1-8b) — Hugging Face
- [generative-computing/mellea](https://github.com/generative-computing/mellea) — GitHub (Apache-2.0)
- [PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers (arXiv:2612.06258)](https://arxiv.org/pdf/2612.06258) — arXiv Preprint
