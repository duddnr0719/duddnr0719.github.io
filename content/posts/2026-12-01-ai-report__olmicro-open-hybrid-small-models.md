---
weight: 213
title: "Olmicro — 4:1 하이브리드 구조와 1,707개 체크포인트로 소형 언어 모델 연구를 다시 연다"
date: 2026-12-01T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> Ai2가 275M ~ 2.7B 하이브리드 5종과 체크포인트 1,707개를 공개했음 — 2.7B 64K 메모리를 풀 어텐션 대비 79% 줄이고 절반 미만 토큰으로 동급 모델을 따라잡음 !

# 개요
- 무엇 : Allen Institute for AI(Ai2)가 2026.11.30 완전 오픈 소형 모델 Olmicro(275M · 450M · 810M · 1.4B · 2.7B)를 공개함.
- 한 줄 정의 : Olmicro는 Gated DeltaNet과 풀 어텐션을 4:1로 섞은 5개 크기의 완전 오픈 베이스 모델 패밀리다.
- 원문 : [Introducing Olmicro: Small, efficient hybrid models built in the open](https://huggingface.co/blog/allenai/olmicro)

# 그래서 도대체 뭔데 ?
- Pythia(2023)는 12B도 MMLU 무작위(25%) · 문맥 2,048 토큰뿐이라 장문맥 · 후학습 연구엔 못 씀.
- Qwen3.5 · Gemma 3 · Llama 3.2는 가중치만 공개됐고(소형 Gemma 3 · Llama 3.2는 증류), Olmo 3 같은 완전 오픈은 7B부터라 대부분 연구자 예산엔 벅참.
- Olmicro는 275M ~ 2.7B 5종을 **단일 GDN 하이브리드 · 3단계 레시피**로 학습해 체크포인트 1,707개 · 옵티마이저 · 데이터 · 코드를 Apache 2.0(데이터 ODC-BY 1.0)으로 열었음.
	- 💡 GDN(Gated DeltaNet) : 이전 토큰을 고정 크기 상태(O(1))에 압축하는 순환형 리니어 어텐션이다.

# 어떻게 동작하나 ?
1. 4:1 하이브리드 + NoPE
	- 💡 NoPE : 위치 인코딩 없는 설계다 (Olmicro에선 GDN이 위치 정보를 맡음).
	- GDN 4층 + 풀 어텐션 1층 반복(2.7B는 30층 중 풀 어텐션 6층). 5층 중 1층만 KV 캐시가 늘어 2.7B 64K 추정 메모리가 1.55GiB(어텐션 1.5GiB + GDN 48MiB)임.
	- 풀 어텐션 출력 게이트로 학습 안정성을 높이고 양쪽 정규화(`x + Norm(f(Norm(x)))`)로 깊은 층 게이트 포화를 막음 (임베딩 RMSNorm · 헤드별 QK-norm · 헤드 차원 128 · `8 d_model` FFN).
	→ RoPE가 없어 YaRN 없이 같은 구조로 64K까지 확장함.
2. 3단계 학습과 1,707개 체크포인트
	- 사전학습(8,192)은 비임베딩 파라미터당 2,000 토큰(423B ~ 5.07T)임. 중간학습(8,192) · 장문맥(64K)은 각 100B 토큰임.
	- 단계마다 학습률 0으로 끝내고 가중치만 이어 새 옵티마이저로 시작. 매 1,000 스텝(장문맥 2.7B 미만 5,000 스텝)마다 저장해 총 1,707개 체크포인트를 공개함.
	→ B300 8-GPU(50% MFU) 환산 275M 1.0 노드-일(1노드 약 하루), 2.7B 103 노드-일(16노드 약 일주일)임.
3. 저비용 후학습 (RL-Zero · SFT)
	- 💡 RL-Zero : SFT 없이 베이스에 바로 강화학습을 거는 방식이다 (Olmicro는 GRPO 사용).
	- GRPO 400 스텝(32K 롤아웃)으로 전 크기 MATH-500이 2배 이상 오름 (1.4B 이하 1노드 2.7 ~ 6.5시간, 2.7B 1 ~ 2노드 11.1시간).
	- 1B 미만은 2.7B 풀 결합 + 보상이 모두 같은 그룹 제외로 성능을 높였고, 2.7B는 32K가 8K 대비 AIME 2026 pass@1을 4.7점 더 올림.
	- Dolci 3 Think SFT 적용 시 2.7B가 AIME 2026 35.3%까지 도달함.
	→ B300 1 ~ 2노드로 32K 추론 RL 실험이 가능해짐.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : Pythia는 2,048 토큰 순수 트랜스포머, Olmo 3는 슬라이딩 윈도우 3:1 + RoPE/YaRN + 옵티마이저 승계, Olmo Hybrid는 GDN 3:1 + DroPE · 7B 단일 크기였음.
- 이번 방식 : 4:1 GDN + NoPE + 양쪽 정규화 + 독립 옵티마이저로 통일 · 단순화해 5종을 같은 레시피로 학습함.
→ 작은 4개 회귀선이 2.7B OlmoBaseEval 평균을 0.4점 이내로 예측하고, 275M부터 35개 중 28개 벤치마크가 무작위 +5점 이상 기준을 넘음 (2.7B 전부 통과).

# 숫자로 보면
| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| 65,536 토큰 문맥 메모리 (2.7B 설정 추정) | 7.50GiB (가상 풀 어텐션 2.7B) / 4.50GiB (SmolLM3 3B) / 7.00GiB (Llama 3.2 3B) | 1.55GiB (가상 풀 어텐션 대비 -79%, Olmicro 2.7B) | HF 블로그 |
| OlmoBaseEval 5개 클러스터 평균 (37개 오픈 베이스 비교) | 56.7 (SmolLM3 3B · 11.2T 토큰) | 56.5 (Olmicro 2.7B · 5.27T 토큰) | HF 블로그 |
| OlmoBaseEval 생성형 QA (DROP · SQuAD · CoQA 등) | 67.8 (SmolLM3 3B) / 64.5 (Qwen2.5 3B) | 68.6 (Olmicro 2.7B) | HF 블로그 |
| MATH-500 (RL-Zero 400 스텝 · 32K · 4샘플 · 2.7B) | 37.4% (2.7B 베이스) | 77.3% (11.1시간 · 8 ~ 16× B300) | 테크 리포트 Table 5 |
| GSM8K Platinum (RL-Zero 400 스텝 · 2.7B) | 68.3% (2.7B 베이스) | 90.3% | 테크 리포트 Table 5 |
| AIME 2026 pass@1 (RL-Zero 400 스텝 · 32샘플 · 2.7B) | 1.5% (베이스) / 9.8% (8K 한도) | 14.5% (32K 한도 · 피크 15.2%) | 테크 리포트 Table 6 |
| AIME 2026 pass@1 (후학습 · 32샘플) | 1.5% (Qwen3.5 2B) / 38.9% (Qwen3.5 4B) | 35.3% (Olmicro 2.7B · Dolci 3 Think SFT) | 테크 리포트 Table 8 |
| MMLU CoT / IFEval (후학습 · 1샘플) | 76.7% / 72.6% (Qwen3.5 2B) | 55.0% / 66.7% (Olmicro 2.7B · Dolci 3 Think SFT) | 테크 리포트 Table 8 |

# 주의할 점 / 한계
- 영역 편차 : 베이스는 수학 · 코드 특화 모델보다 약함. SFT 2.7B는 AIME(35.3%) · GSM8K Platinum(91.1%) · LCB lite(49.3%)에서 Qwen3.5 2B를 앞서나 MMLU CoT · IFEval은 밀리고 810M(AIME 23.5%)이 1.4B(19.1%)를 앞섬.
- 장문맥 한계 : 128K에선 HELMET · RULER-10 · StateBench 모두 급락. 32K 종합 · 상태당 효율은 Qwen3.5 · Gemma 4 · Granite 4.0 H가 우위임 (장문서 QA · ICL은 2.7B가 Qwen3.5 4B · Gemma 4 E4B를 앞섬).
- 수치 조건 : 1.55GiB 메모리 · 32K 상태 비용은 설정 계산치, 노드-일은 B300 8-GPU(50% MFU) 환산치(RL-Zero는 B300 실측)이며 회귀선은 2.7B 이후 외삽 안 함.
- 재현 · 서빙 : 3단계 장문맥 데이터 원본 미공개(Olmo Hybrid 믹스 대체), 2단계 810M · 1.4B는 0.18% 토큰 차이. `transformers` · `vLLM` 미병합이라 `trust_remote_code=True`나 플러그인, 빠른 GDN 커널엔 `flash-linear-attention==0.5.2` 필요 (vLLM · FlashAttention 4 충돌).
- 아직 확인 안 된 것 : 소비자 GPU 실측 tok/s, 양자화 성능 저하 — 원문에 없음.

# 정리
- 275M ~ 2.7B 하이브리드 5종과 체크포인트 1,707개 · 옵티마이저까지 연 현대판 Pythia임.
- 4:1 GDN으로 2.7B 64K 메모리를 1.55GiB(추정)로 줄였고, B300 1 ~ 2노드 RL-Zero로 2.7B MATH-500을 77.3%까지 올렸음.
- 대형 클러스터 없이 스케일링 · 장문맥 · 추론 후학습을 통제 실험할 연구자와 소형 베이스 모델을 파인튜닝할 개발자에게 쓸 만함.

# 참고
- [Introducing Olmicro: Small, efficient hybrid models built in the open](https://huggingface.co/blog/allenai/olmicro) — Hugging Face Blog (Allen AI)
- [Olmicro: Scaling Down to Accelerate the Science of Language Models](https://allenai.org/papers/olmicro) — Allen Institute for AI Tech Report
- [Olmicro Collection (Models & Checkpoints)](https://huggingface.co/collections/allenai/olmicro) — Hugging Face
- [allenai/olmicro](https://github.com/allenai/olmicro) — GitHub
