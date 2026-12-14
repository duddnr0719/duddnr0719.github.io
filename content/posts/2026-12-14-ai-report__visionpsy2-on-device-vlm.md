---
weight: 225
title: "VisionPsy2 — 850M으로 2B 모델을 넘고 490M까지 깎아낸 온디바이스 VLM"
date: 2026-12-14T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 850M으로 평가된 2B급 평균을 넘고, 490M까지 깎고도 원본 0.8B를 앞서는 온디바이스 VLM이 Apache 2.0으로 풀렸다 !

# 개요
- 무엇 : Tether AI Research가 2026.12.03 Qwen3.5-0.8B 기반 온디바이스 VLM VisionPsy2(850M · 490M)를 공개함.
- 한 줄 정의 : VisionPsy2는 1B 미만 파라미터로 문서 OCR · 시각 추론 · 다중 이미지 · 멀티턴 대화를 로컬에서 돌리는 경량 VLM이다.
- 원문 : [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog)

# 그래서 도대체 뭔데 ?
- 1B 미만 모바일 VLM은 기본 작업과 밀집 문서 해석에 약했고, 2B ~ 4B는 발열과 지연이 컸음.
- Qwen3.5-0.8B(12레이어 ViT + 24레이어 Gated DeltaNet · 풀 어텐션 3:1 디코더, 131,072토큰)에서 두 모델을 만듦.
- **850M**은 구조를 유지해 2B 증류 · 병렬 GRPO · 정렬로 26개 벤치마크 평균을 59.70 → 69.30으로 올렸고, **490M**은 3단계 프루닝과 증류 · 후학습으로 파라미터 44%를 줄이고도 60.98로 원본을 앞섬.
  - 💡 BiLD : 티처(Qwen3.5-2B) 출력 로짓 분포를 교차 엔트로피와 함께 배우는 로짓 증류.
  - 💡 2-Sign Test : 직전 스텝 역행(Test A) · 잔차 상쇄(Test B)를 코사인 부호로 가려 제거할 레이어를 고르는 기준.
  - 💡 Vocabulary Surgery : 쓰지 않는 문자군 토큰 · 임베딩 행을 잘라 재인덱싱하는 압축.

# 어떻게 동작하나 ?
1. VisionPsy2-490M 3단계 프루닝
   - **깊이 (24L → 20L → 18L → 16L)** : 2,000샘플 단일 패스로 비주얼 토큰 기준 위반 없는 free layer부터 4 → 2 → 2개 줄이고, 단계마다 24L 부모 대비 forward KL 증류(alpha 0.5, tau 2.0)로 복구함.
   - **MLP 너비 (3584 → 1828)** : 어텐션 · Gated DeltaNet은 두고 디코더 레이어 파라미터 약 53%인 MLP 중간 차원만 2차 Taylor 민감도로 줄여 레이어별 히든 상태 증류(HKD)로 복구함.
   - **어휘 수술 (594M → 490M)** : 248,320토큰 중 순수 비라틴 104,064개(약 107M)를 빼 144,256개로 재인덱싱함.
   → 0.5B 미만 처음 사전학습의 표현 용량 부족을 피하며 `Qwen3_5ForConditionalGeneration` 호환을 지킴.
2. BiLD 증류 SFT + 병렬 GRPO
   - 850M은 전 SFT에 Qwen3.5-2B top-8 BiLD를 섞고 2.52M 트렁크 뒤 8개 특화 분기를 웨이트 수프로 합침(내부 개발 평균 58.88 → 64.60). 490M은 2.52M BiLD 트렁크 · 순차 어닐링 뒤 6개 중 5개 분기를 TIES 병합함.
   - 동일 체크포인트에서 pass@8 필터링으로 단기 GRPO를 병렬 실행함(850M 여러 라운드 약 40회, 490M 5라운드). OCR · 표 · 수학 등은 프로그램 검증기, 제약 지시 따르기는 Qwen3.6-27B 저지를 씀.
   - 병렬 벡터가 거의 직교(490M 코사인 0.05 ~ 0.10)해 합쳐도 간섭이 적음(850M 내부 개발 평균 64.60 → 68.85).
   → 이질적 능력을 치명적 간섭 없이 한 가중치에 쌓음.
3. 온폴리시 정렬
   - 자체 3,262문항 AlignEval에서 850M은 온폴리시 DPO 2단계 병합 + 능력 리플레이를 섞은 정렬 GRPO 4라운드로 46.9 → 67.7을 찍음.
   - 490M은 약 10.5k 온폴리시 선호 쌍에 NLL · yes/no 앵커를 붙여 평균 벤치마크 하락 약 0.2점으로 33.1 → 45.0으로 올림.
   → 시각 추론을 유지하며 멀티턴 어시스턴트 일관성을 확보함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 0.5B 미만을 처음부터 학습하거나 잔차 스트림 변화 크기만 보고 레이어를 잘랐음. 일반 SFT는 1B 미만에서 빨리 정체되고 순차 RL은 간섭이 생겼으며, 다국어 임베딩(30 ~ 45%)도 안고 갔음.
- 이번 방식 : 2-Sign Test로 push-pull 레이어를 지키며 깊이 · 너비 · 어휘를 줄이고, BiLD · 직교 병렬 GRPO로 성능을 올리며 표준 포맷을 유지함.
→ 패치 없이 기본 Transformers · vLLM · llama.cpp · QVAC SDK에서 바로 돌며, 26개 평균에서 850M은 평가된 2B급(Qwen3.5-2B)을 넘고 490M은 원본을 앞섬.

# 숫자로 보면
26개 벤치마크는 자체 VLMEvalKit(non-thinking · greedy · Qwen3.6-27B 저지), 모바일 속도는 llama.cpp Q4_0(512x512) 기준이다.

| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| 26개 벤치마크 평균 (vs 기반 모델) | Qwen3.5-0.8B (0.87B) : 59.70 | VisionPsy2-850M : **69.30** (+9.60) / 490M : **60.98** | [850M 모델 카드](https://huggingface.co/qvac/VisionPsy2-850M) · [490M 모델 카드](https://huggingface.co/qvac/VisionPsy2-490M) |
| 26개 벤치마크 평균 (vs 2B급) | Qwen3.5-2B (2.02B) : 69.25 | VisionPsy2-850M (0.85B) : **69.30** | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) |
| 26개 벤치마크 평균 (vs 0.5B급) | VisionPsy-Nano-460M v1 : 51.81 / LFM2.5-VL-450M : 51.16 | VisionPsy2-490M (0.49B) : **60.98** (25/26 1위) | [490M 모델 카드](https://huggingface.co/qvac/VisionPsy2-490M) |
| DocVQA / ChartQA (문서 · OCR) | Qwen3.5-0.8B : 92.28 / 72.88 | 850M : **95.55** / **81.20** (490M : 92.26 / 78.60) | [850M 모델 카드](https://huggingface.co/qvac/VisionPsy2-850M) · [490M 모델 카드](https://huggingface.co/qvac/VisionPsy2-490M) |
| OmniDocBench (레이아웃 · 표) | Qwen3.5-2B : 66.20 / Qwen3.5-0.8B : 59.20 | 850M : **70.80** (490M : 51.40) | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) · [850M 모델 카드](https://huggingface.co/qvac/VisionPsy2-850M) · [490M 모델 카드](https://huggingface.co/qvac/VisionPsy2-490M) |
| MM-IFEval (엄격 지시 따르기) | Qwen3.5-2B : 52.10 / Qwen3.5-0.8B : 38.11 | 850M : **58.35** (490M : 47.14) | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) · [850M 모델 카드](https://huggingface.co/qvac/VisionPsy2-850M) · [490M 모델 카드](https://huggingface.co/qvac/VisionPsy2-490M) |
| AlignEval (자체 3,262문항 정렬) | Qwen3.5-0.8B : 43.0 / Qwen3.5-4B : 59.7 | 850M : **67.7** / 490M : **45.0** | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) |
| Galaxy S26+ TTFT / 디코드 (512x512, Q4_0) | Qwen3.5-2B : 5.93s / 36.5 tok/s | 850M : **2.08s / 74.9 tok/s** · 490M : **1.86s / 120.5 tok/s** | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) |
| Galaxy S26+ Peak RSS (512x512, Q4_0) | Qwen3.5-2B : 2,685MiB | 850M : **1,209MiB** / 490M : **776MiB** | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) |
| iPhone 17 TTFT / 디코드 (512x512, Q4_0) | Qwen3.5-2B : 0.53s / — | 850M : **0.22s / 98.4 tok/s** · 490M : **0.17s / 173.5 tok/s** | [공식 블로그](https://huggingface.co/blog/qvac/visionpsy2-blog) · [850M 모델 카드](https://huggingface.co/qvac/VisionPsy2-850M) · [490M 모델 카드](https://huggingface.co/qvac/VisionPsy2-490M) |

# 주의할 점 / 한계
- **490M 비라틴 제거** : 한글 · CJK 등 순수 비라틴 104,064토큰이 빠져 한국어 등 비라틴 다국어는 850M을 써야 함.
- **작업 · 안전** : 장문 수학 증명 · 다중 페이지 PDF 추론은 더 큰 모델이 맞고, 인간 검증 없는 자율 의료 진단 · 고위험 법률 자동화엔 부적합함(연구 · 교육 목적 배포 명시).
- **고해상도 지연** : 2048x1024 TTFT(490M ~ 850M)는 iPhone 17이 2.37s ~ 2.76s지만 Galaxy S26+(31.25s ~ 33.10s) · Pixel 11 Pro(34.71s ~ 37.62s)는 30초를 넘김.
- **수치 조건** : 자체 평가이며 OCR · 문서 5종(TextVQA · DocVQA · InfoVQA · ChartQA · OCRBench)을 정확 문자열 일치 대신 Qwen3.6-27B 저지로 채점함. 모바일 속도는 Q4_0 GGUF 기준이지만, 공개 정확도 표에는 양자화 조건이 별도 기재되지 않음(기본 가중치 BF16).
- **실행 함정** : 이미지를 텍스트 앞에 둬야 하며 `llama-server`는 `--chat-template-kwargs '{"enable_thinking":false}'`가 없으면 `content`가 빔.
- **미확인** : Q4_0 · `q4_k_m-imat` 양자화 정확도 저하, 프루닝 · 학습 코드 공개, 제3자 검증은 원문에 없음.

# 정리
- 0.8B를 2-Sign Test 깊이 · MLP 너비 · 어휘 단위로 압축(490M)하고 두 모델 모두 BiLD 증류 · 병렬 GRPO로 올린 뒤, 표준 포맷(safetensors · GGUF) 가중치를 Apache 2.0으로 공개한 점이 새롭다.
- 로컬 OCR · 영수증 파싱 · 온디바이스 에이전트를 시험한다면 다국어는 850M, 영어 · 라틴 문자권 초경량은 490M을 llama.cpp · QVAC SDK로 돌려볼 만함.

# 참고
- [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog) — Hugging Face Blog (Tether AI Research)
- [qvac/VisionPsy2-850M](https://huggingface.co/qvac/VisionPsy2-850M) — Hugging Face Model Card
- [qvac/VisionPsy2-490M](https://huggingface.co/qvac/VisionPsy2-490M) — Hugging Face Model Card
- [qvac/VisionPsy2-850M-GGUF](https://huggingface.co/qvac/VisionPsy2-850M-GGUF) — Hugging Face GGUF Weights
- [qvac/VisionPsy2-490M-GGUF](https://huggingface.co/qvac/VisionPsy2-490M-GGUF) — Hugging Face GGUF Weights
- [tether-ai-research/qvac-visionpsy2](https://github.com/tether-ai-research/qvac-visionpsy2) — GitHub
