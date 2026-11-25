---
weight: 206
title: "Hugging Face Harness Adapters — 에이전트 하네스 안에서 LoRA를 강화학습해 도구 호출을 절반 넘게 줄인다"
date: 2026-11-25T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 베이스 가중치는 동결하고 실제 에이전트 하네스 안에서 LoRA만 강화학습해 정확도는 올리고 도구 호출은 절반 넘게 줄이는 레시피다 !

# 개요
- 무엇 : Hugging Face가 2026.11.20 공개한 Harness Adapters 레시피와 `Qwen3.8-27B` 어댑터 4종(전용 3종 · 병합 1종).
- 한 줄 정의 : 실제 코딩 하네스(`Pi` · `OpenCode` · `Hermes Agent`)를 수정 없이 돌리고, 그 안에서 모델이 생성한 토큰 그대로 LoRA만 RL 학습하는 방식이다.
- 원문 : [Introducing harness adapters: adapt your favorite model to your harness to improve performance and cost](https://huggingface.co/blog/harness-adapters-at-scale)

# 그래서 도대체 뭔데 ?
- 범용 모델은 프롬프트 · 도구 · 루프가 다른 특정 하네스에 붙이면 성능과 토큰 효율을 다 끌어내지 못함.
- `Qwen3.8-27B`를 동결하고 하네스별 LoRA(`r=32`)만 실제 하네스 안에서 GRPO로 RL 학습함. `Pi` + Terminal-Bench 2.1(thinking off) 기준 pass@1은 39% → 55%로 오르고 태스크당 평균 토큰은 2.9K → 1.5K로 줄어듦.
- 세 어댑터의 가중치 변화가 거의 직교(코사인 유사도 0.01 ~ 0.02)해 무학습 병합판 `Super-adapter`도 만듦.
	- 💡 에이전트 하네스 : 모델 바깥에서 프롬프트 · 도구 · 루프를 제어하는 틀(`Pi` · `OpenCode` · `Hermes Agent`).
	- 💡 GRPO : 같은 문제의 여러 롤아웃을 상대 비교해 보상 높은 궤적을 강화하는 RL 기법.

# 어떻게 동작하나 ?
1. **태스크 필터링 (`Repo2RLEnv` · `openenv validate`)**
	- Hub 후보 1,127개 중 `openenv validate` 통과분 858개(저장소당 40개 상한)와 Tasksmith 24개로 Harbor 포맷 871개(SWE-smith 717 · SWE-Gym 130 · Tasksmith 24)를 모으고 난이도 필터(442개 중 일부 해결 171개)를 적용함. 최종 학습은 `scale800-harbor` 750개 + `TermGrade` 300개(1,050개)를 패밀리(저장소 · 태스크)별로 교차 배치함.
	→ 깨진 검증기와 GRPO 신호 없는 태스크를 미리 제외함.
2. **하네스 내부 비동기 RL (`AsyncGRPOTrainer`)**
	- `Pi` 1.5.2 · `OpenCode` 2.2.7 · `Hermes Agent` v0.22.6을 Docker에 수정 없이 띄우고 프록시가 vLLM 토큰 · 로그 확률을 재토큰화 없이 기록함. 하네스당 2×B200(vLLM 1 · 학습 1)으로 LoRA(`r=32` · `alpha=64` · LR `2e-5`) · thinking off · 도구 효율 보너스 `0.1` 조건, 3개 하네스 누적 598스텝(167M 토큰) 학습함.
	→ 배포 하네스를 그대로 써 루프 불일치를 없애고, 궤적이 짧아질수록 토큰 예산 안에 더 많은 그룹이 들어감.
3. **보상 해킹 차단 (`safeagents`)**
	- 리버스 프록시가 요청 검사 · `atif-scan` · 정규식 플러그인으로 도구 호출을 10 ~ 20ms 안에 검사함(3개 실행 합산 1.3M 호출 중 647건 차단).
	→ 테스트 변조 · 미선언 호출을 실행 전 막아 보상 0을 주고, 차단 호출의 토큰 · 로그 확률은 남겨 GRPO가 편법을 억제함.
4. **무학습 병합 (`PEFT cat`)**
	- 전용 3종(`pi` 160 · `hermes` 160 · `opencode` 150스텝)을 `combination_type="cat"`으로 rank 96(`3 × 32`) 단일 LoRA로 묶고 가중치 `1/2`을 적용함.
	→ 추가 학습 없이 vLLM(`--max-lora-rank 128`) · `llama.cpp`(GGUF)에 하나만 올려 세 하네스에 함께 씀.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : `verl` · `SkyRL-Gym` · `rLLM` 등은 프레임워크 인터페이스에 맞춰 에이전트 루프를 재구현함. 전체 가중치를 튜닝 · 병합하면 하네스마다 풀 모델(`Qwen3.8-27B` BF16 약 54GB)을 따로 서빙해야 함.
- 이번 방식 : 실제 하네스를 그대로 돌려 LoRA만 학습함. vLLM 베이스 1벌에 여러 어댑터를 동시 서빙 가능함(선행 `LFM2.5-24B-A2B` 9개 체크포인트 · 1,350세션 평가 시 풀 병합 추산 약 $90 → 단일 H200 LoRA 약 $5).
→ 하네스별 프롬프트 · 도구 · 제어 흐름에 그대로 맞춰 학습하고, 베이스 1벌로 평가 · 서빙 부담을 줄임.

# 숫자로 보면
| 항목 | 이전 (베이스) | 이번 (어댑터) | 출처 |
|---|---|---|---|
| SWE-bench Pro (hard 51) · Pi · thinking off | 40.0% | 64.0% (도구 호출 -60%) | HF 공식 블로그 · 모델 카드 |
| SWE-bench Pro (hard 51) · OpenCode · thinking off | 35.3% | 51.0% (도구 호출 -72%) | HF 공식 블로그 · 모델 카드 |
| SWE-bench Pro (hard 51) · Hermes Agent · thinking off | 29.4% | 43.1% (도구 호출 -56%) | HF 공식 블로그 · 모델 카드 |
| Terminal-Bench 2.1 · Pi · thinking off | 40.0% | 56.5% (도구 호출 -56%) | HF 공식 블로그 · 모델 카드 |
| Terminal-Bench 2.1 · Hermes Agent · thinking off | 44.7% | 58.8% (도구 호출 -70%) | HF 공식 블로그 · 모델 카드 |
| Terminal-Bench 2.1 · OpenCode · thinking off | 47.6% | 52.4% (도구 호출 -53%) | HF 공식 블로그 · 모델 카드 |
| Super-adapter 6쌍 평균 (thinking off) | 39.5% | 49.0% (호출 53 ~ 73% 감소 · 토큰 44 ~ 60% 감소) | Super-adapter 모델 카드 |
| Super-adapter 6쌍 평균 (thinking on, `xhigh`) | 55.5% | 63.5% (호출 19 ~ 48% 감소) | Super-adapter 모델 카드 |
| 하네스 전이 (`pi` 어댑터 → OpenCode · TB 2.1) | 44.8% | 54.0% (호출 약 -45%) | HF 공식 블로그 |
| OOD (AutomationBench 300 · 자체 루프) | 23.0% | Pi 27.0% · OpenCode 25.3% · Super 23.7% · Hermes 17.7% | HF 공식 블로그 |

- 조건 : 상단 8행은 공통 채점(SWE-bench Pro 50 ~ 51개 · Terminal-Bench 2.1 82 ~ 85개) · pass@1 · temperature 0.8 · 컨텍스트 131,072 · 100스텝 상한(하네스 전이는 쌍대 비교, OOD는 AutomationBench 300개 자체 루프). 호출 · 토큰 감소는 양쪽 해결 태스크 중앙값임.
- thinking on(`xhigh`)은 미학습인데도 `Super-adapter`가 6쌍 중 5승 1무(SWE-bench Pro OpenCode +19.6p · Hermes +15.7p). thinking off는 6쌍 중 4쌍에서 전용이 높음(SWE-bench Pro Pi 64.0% vs 46.0%).

# 주의할 점 / 한계
- **추론 누출** : non-thinking 어댑터가 도구 호출 직전 `..wait?` 같은 짧은 추론 텍스트를 끼워 thinking 모드처럼 동작함. 저자들도 순수 thinking · 하이브리드 학습의 후속 검증이 필요하다고 밝힘.
- **선택 편향 · 표본 수** : 가중치 `1/2`을 step-120으로 Terminal-Bench 2.1에서 골라 해당 점수가 낙관적일 수 있음(SWE-bench Pro 미사용). 단일 행 표본(50 ~ 51개 · 82 ~ 87개)이 적어 신뢰구간이 넓고(±8.2 ~ ±16.5p) 다수가 노이즈 범위라 6쌍 합산(p < 0.001 · p = 0.004)에서 유의성이 확인됨.
- **비교 조건** : 하네스별 기본 설정 · 컨텍스트 처리가 달라 하네스 간 비교는 불가함. 131,072 토큰(네이티브 262,144) 초과 시 실패 처리되며, 100스텝 제한 안에서 베이스 예산 소진 문제를 완주한 효과도 포함됨.
- **원문에 없는 것** : GGUF(`Q8_0` 권장) 재평가, `Qwen3.8-27B` 총 GPU 시간 · 비용, 하네스 도구 변경 시 내구성은 원문에 없음.

# 정리
- 실제 코딩 하네스 안에서 LoRA만 비동기 RL 학습해 정확도와 도구 효율을 높이고, 무학습 `Super-adapter`까지 합쳐낸 레시피임.
- `Pi` · `OpenCode` · `Hermes Agent` 로컬 사용자는 공개 어댑터를 바로 쓸 수 있음(단일 + thinking off는 전용, 복수 · thinking on은 `Super-adapter`). 자체 코드베이스 · 다른 하네스에도 공개 레시피로 어댑터를 학습해볼 수 있음.

# 참고
- [Introducing harness adapters: adapt your favorite model to your harness to improve performance and cost](https://huggingface.co/blog/harness-adapters-at-scale) — Hugging Face Blog
- [harness-hub/Qwen3.8-27B-super-adapter](https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter) — Hugging Face Model Card
- [Qwen3.8-27B Harness Adapters Collection](https://huggingface.co/collections/harness-hub/qwen38-27b-harness-adapters) — Hugging Face
- [huggingface/Repo2RLEnv](https://github.com/huggingface/Repo2RLEnv) — GitHub
- [Harness adapters: Safe RL for efficient agentic development](https://huggingface.co/blog/harness-hub/harness-adapters) — Hugging Face Community Blog
