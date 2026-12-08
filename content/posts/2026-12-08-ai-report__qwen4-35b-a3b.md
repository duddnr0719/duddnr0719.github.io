---
weight: 218
title: "Qwen4-35B-A3B — 20B N-gram 오프로드와 하이브리드 희소 어텐션으로 1M 컨텍스트를 로컬에 올린다"
date: 2026-12-08T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 활성 약 3.8B로 1M 멀티모달 문맥을 다루고 20.5B N-gram을 RAM · SSD로 빼 단일 GPU · 로컬에 올린 오픈 모델이다 !

# 개요
- 무엇 : Alibaba Qwen Team이 2026.12.04에 멀티모달 MoE `Qwen4-35B-A3B`를 Apache-2.0으로 공개함.
- 한 줄 정의 : 3:1 선형 · 희소 어텐션과 N-gram 오프로드로 1M 문맥을 다루는 멀티모달 MoE다.
- 원문 : [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4)

# 그래서 도대체 뭔데 ?
- `Qwen3.8-Flash-Next` 프리뷰의 Qwen4 설계를 프로덕션으로 낸 오픈 모델임 (`Qwen4-Max`와 동일 구조 · 학습 기법).
- 이름은 `35B-A3B`지만 HF 블로그 기준 메인 35B(활성 약 3.8B) + PLE 20.5B = 약 56B임 (모델 카드 : 35B + 20B N-gram + 2B MTP, 3B 활성).
- 네이티브 1,048,576 토큰(1M) · 텍스트 · 이미지 · 비디오 입력(텍스트 출력) · `reasoning_effort`(`xhigh` · `high` · `low` · `off`) 지원.
	- 💡 Gated DeltaNet : 토큰마다 고정 상태를 갱신하는 선형 어텐션.
	- 💡 QSA (Qwen Sparse Attention) : 인덱서가 고른 상위 블록만 보는 희소 어텐션.
	- 💡 PLE (Per-Layer N-gram Embedding) : 2번째 레이어 10,000,000개 테이블.
	- 💡 MTP (Multi-Token Prediction) : 메인 가중치와 분리된 1레이어(2B) 드래프터.

# 어떻게 동작하나 ?
1. **3:1 하이브리드 (40레이어)**
	- `3 × Gated DeltaNet → 1 × QSA` 10회 + 매 레이어 MoE.
	- QSA는 MQA 인덱서로 4토큰 그룹 채점 → 512그룹(2,048토큰) + 잔여 최대 3토큰만 읽음.
	→ 1M 문맥에서도 QSA 대상은 최대 2,048 + 3토큰.
2. **게이트 잔차 4스트림 + PLE 오프로드**
	- 2,048차원 4스트림(Bottleneck Rank 256)을 게이트로 섞어 블록에 넣고 출력을 스트림별 게이트로 스케일링해 더함.
	- PLE(20.5B)는 토큰당 16행(바이그램 8 · 트라이그램 8)만 조회해 짧은 컨볼루션으로 섞음.
	→ PLE를 RAM(vLLM FP8 20.5GB · BF16 41GB) · SSD(oMLX)로 빼 GPU 가중치는 FP8 39.7GB(BF16 72.7GB).
3. **MoE · ViT · NVFP4 KV · MTP**
	- MoE는 256개 중 8개 + 공유 1개. ViT는 이미지 16 × 16(2 × 2 병합) · 비디오 `fps=2`(2프레임 쌍 어텐션).
	- QAT NVFP4 KV(BF16 대비 약 3.6배 축소, 인덱서 FP8)로 캐시를 줄이고 MTP(2B)로 가속함.

# 기존이랑 뭐가 다른가 ?
- 이전 비교군 : `Qwen3.8-27B`는 에이전트 · 소프트웨어 · 의료가 낮았고, 상위 점수는 훨씬 큰 `Qwen3.8-Flash-Next` 쪽이었음.
- 이번 방식 : 3:1 어텐션 · NVFP4 KV로 캐시를 줄이고 PLE 오프로드로 품질 보강. Day-0에 llama.cpp(`Q4_K_M` · `Q6_K` · `Q8_0`) · oMLX(`oQ4e`) · vLLM · SGLang 지원.
→ 활성 3B ~ 3.8B로 `Qwen3.8-27B`를 앞서며 `Qwen3.8-Flash-Next`와 비슷하거나 일부 앞섬.

# 숫자로 보면

12개 공식 벤치마크 (`Work360` 자체, `Chartography` 자사 `min_pixels` 4096 × 32 × 32, AA = Artificial Analysis).

| 항목 | Qwen3.8-27B | Inkling2 Mini | Qwen3.8-Flash-Next | Qwen4-35B-A3B | 출처 |
|---|---|---|---|---|---|
| DeepSWE v1.1 (소프트웨어) | 42.2 | 48.2 | 58.7 | 61.8 | 모델 카드 · HF 블로그 |
| Terminal Bench 4.1 (터미널) | 5.6 | 5.6 | 24.2 | 21.2 | 모델 카드 · HF 블로그 (AA) |
| FrontierCode-AA 2.0 (소프트웨어) | 14.9 | 15.1 | 27.1 | 16.1 | 모델 카드 · HF 블로그 (AA) |
| NL2Repo (레포 개발) | 42.3 | 41.8 | 48.1 | 51.7 | 모델 카드 |
| AutomationBench-AA (자동화) | 48.2 | 41.8 | 55.9 | 57.9 | 모델 카드 · HF 블로그 (AA) |
| APEX Agents v1.1 (에이전트) | 47.5 | 50.9 | 61.0 | 59.0 | 모델 카드 · HF 블로그 (Mercor) |
| AA-Briefcase v1.1 (Elo) | 1391 | 1263 | 1567 | 1486 | 모델 카드 · HF 블로그 (AA) |
| Work360 (전문 업무 · 자체) | 37.1 | 30.4 | 43.7 | 42.9 | 모델 카드 |
| HealthBench Professional (의료) | 29.8 | 45.7 | 34.8 | 47.4 | 모델 카드 · HF 블로그 |
| GPQA (대학원 추론) | 89.2 | 86.9 | 91.7 | 86.9 | 모델 카드 |
| Chartography (차트 이해) | 27.8 | 22.1 | 24.6 | 27.8 | 모델 카드 · HF 블로그 |
| VideoIndex (비디오 이해) | 51.9 | 44.0 | 51.4 | 52.9 | 모델 카드 |

메모리 · 속도 · RL 실측.

| 항목 | 조건 | 수치 | 출처 |
|---|---|---|---|
| GPU 상주 가중치 | vLLM (FP8 / BF16) | 39.7GB / 72.7GB | vLLM 레시피 |
| 호스트 RAM 오프로드 (PLE) | vLLM 기본 (FP8 / BF16) | 20.5GB / 41GB (+ 런타임 여유분) | vLLM 레시피 |
| NVFP4 KV 캐시 크기 | QAT 네이티브 NVFP4 | BF16 대비 약 3.6배 축소 | vLLM 레시피 |
| vLLM 추론 처리량 | 단일 H200 141GB · BF16 · NVFP4 KV · FP8 인덱서 · MTP 2 | 단일 약 330 tok/s (첫 토큰 약 90ms) / 동시 64요청 약 2,660 tok/s | HF 블로그 |
| SGLang 추론 처리량 | 단일 H200 141GB · BF16 · FP8 인덱서 · NEXTN MTP (2 steps · draft 3) | 단일 약 260 tok/s (첫 토큰 약 80ms) / 동시 64요청 약 2,180 tok/s | HF 블로그 |
| llama.cpp + MTP 가속 | Apple Silicon M5 · `Q4_K_M` · draft 3 | 생성 속도 22% 증가 | HF 블로그 |
| TRL `AsyncGRPOTrainer` RL | H200 × 2 · held-out CyberDefense Bench 12개 | 베이스 4/12 → update-50 6/12 → update-100 3/12 | HF 블로그 |

# 주의할 점 / 한계
- **추가 RAM** : PLE용 RAM(FP8 20.5GB · BF16 41GB + 여유분) 별도 필요.
- **낮은 `reasoning_effort` 역효과** : 멀티턴 에이전트에서 재시도로 총 지연 · 토큰 증가 가능 (모델 카드).
- **서빙 · 호환 제약** :
	- 토크나이저 : `tiktoken` · `trust_remote_code=True` 필수, `tokenizer-compat/`는 제어 토큰 ID 차이 가능.
	- LMCache · 샘플링 : LMCache 미지원(`HF_ENABLE_LMCACHE=0`), 높은 `presence_penalty`는 언어 혼합 · 성능 저하 가능.
	- DGX Spark(GB10) : `qwen4` 이미지는 SM121 NVFP4 QSA 미지원 → nightly나 `--kv-cache-dtype fp8`, 비전은 R595+(CUDA 13.2) 필요.
- **벤치마크 약점 · 조건** : `GPQA`(86.9 vs `Qwen3.8-27B` 89.2) · `FrontierCode-AA 2.0`(16.1 vs `Qwen3.8-Flash-Next` 27.1) 밀림. `Work360`은 자체 평가, 속도는 단일 H200 141GB 기준. TRL GRPO는 update 122까지 보상 상승이나 held-out은 update-50 후 하락.
- **아직 확인 안 된 것** : `Qwen3.8-Flash-Next` 크기 · GGUF/`oQ4e` 용량 · 정확도 · M5 tok/s · SSD 지연 · 사전학습 규모는 원문에 없음.

# 정리
- 3:1 어텐션 · PLE 오프로드 · NVFP4 KV · MTP로 활성 3B ~ 3.8B + 1M 멀티모달을 Apache-2.0으로 구현해 `Qwen3.8-27B`를 소프트웨어 · 터미널 · 의료에서 앞섬.
- llama.cpp · oMLX · vLLM · SGLang Day-0 지원으로 단일 GPU(FP8 H100 80GB · BF16 H200 141GB 등) · 로컬 에이전트에 써볼 수 있음 (RAM · LMCache 확인).

# 참고
- [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4) — Hugging Face Blog
- [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B/) — Hugging Face Model Card (Alibaba Qwen Team)
- [Qwen4-35B-A3B on vLLM](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) — vLLM Recipes
- [ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF) — Hugging Face (ggml-org)
