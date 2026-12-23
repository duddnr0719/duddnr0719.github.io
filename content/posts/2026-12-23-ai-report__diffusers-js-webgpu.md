---
weight: 231
title: "Diffusers.js — 257개 WebGPU 커널로 변환 없이 브라우저에서 이미지 · 영상 · 음악을 생성한다"
date: 2026-12-23T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 서버 · API 키 없이 Hub 원본 가중치를 그대로 읽어 브라우저 WebGPU에서 M4 Max 기준 PyTorch MPS급으로 이미지 · 영상 · 음악을 뽑는 JS 라이브러리다 !

# 개요
- 무엇 : Hugging Face가 2026.12.15 공개한 브라우저 로컬 diffusion 라이브러리 (`@huggingface/diffusers@preview`, 본체 Apache 2.0)
- 한 줄 정의 : Diffusers.js는 Hub 원본 가중치를 변환 없이 읽어 WebGPU 커널로 브라우저에서 diffusion 모델을 돌리는 라이브러리다.
- 원문 : [Introducing Diffusers.js](https://huggingface.co/blog/diffusersjs)

# 그래서 도대체 뭔데 ?
- Transformers.js는 2023.02 공개 후 2026.10 한 달 npm 2,450만 회 넘게 다운로드됐지만, diffusion은 크기 · 변환 · 느린 GPU 코드 때문에 미뤄졌음.
- Diffusers.js는 모델을 JS로 구현해 체크포인트를 바로 읽고, 257개 WebGPU 커널 기반으로 로컬 실행함. 프롬프트 · 결과물은 외부로 전송되지 않음.
	- 💡 WebGPU : 브라우저에서 GPU 연산과 WGSL shader를 실행하는 이식형 웹 API

# 어떻게 동작하나 ?
1. `@huggingface/kernels` WebGPU 커널
	- 2026.09.01 207개로 나온 `webgpu-kernels`가 257개로 늘었음. 레포별 `manifest.json` · 테스트 · WGSL 템플릿을 묶고, 고정 revision으로 로드함.
	- Apple M4에서 ORT WebGPU 대비 207개 연산 809개 케이스(개별 연산) 기하평균 2.57×(중앙값 1.90×) 빨랐음.
	→ 개별 연산 특화로 범용 구현의 느린 경로를 피함.
2. 포맷 변환 없는 로딩과 8개 계열
	- 변환 없이 `safetensors` · `GGUF`(llama.cpp 파생 디코더) · `MLX`(1-bit · 2-bit) · `bitsandbytes NF4`를 읽음.
	- Python 시드 대조를 마친 8개 계열 탑재 : 이미지(Qwen-Image 2.1 · FLUX.3 Klein · Ideogram 4.6 · DreamLite · Bonsai Image) · 업스케일(Kandinsky ImageSR 2.0) · 영상(Wan 2.1 1.3B) · 음악(ACE-Step 1.5 XL Turbo).
	→ 저자 배포본 원본 · 양자화 가중치를 그대로 로드함.
3. 메모리 제어와 Python 호환 API
	- `checkAvailability`로 지원 여부를 보고 `device_map: "cpu"` + `enable_model_cpu_offload()`로 단계마다 GPU 메모리를 비움 (`_exclude_from_cpu_offload` 예외 상주).
	- `from_pretrained` · `ModularPipeline` · LoRA · 시드(`Generator`) · `AbortSignal` · Qwen-Image 미리보기(`madebyollin/taeqi2_1`) 지원. CausVid로 Wan 2.1 4스텝, DMD2로 Ideogram 4.6 · Qwen-Image 2.1 Base 2스텝.
	→ Diffusers API를 유지하며 메모리와 스텝을 줄임.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 실행 전 다른 포맷 변환이 필요했고 GPU 코드도 느렸음. Python Diffusers는 Bonsai 2-bit MLX를 못 읽고, Ideogram 4.6 NF4는 CUDA · ROCm 자체 코드에서만 돌아감.
- 이번 방식 : JS로 원본을 읽고 257개 커널 기반으로 실행해, M4 Max(`enable-unsafe-webgpu`) 1스텝이 PyTorch 2.14 MPS 대비 1.00× ~ 1.18×임.
→ 변환 · 속도 장벽을 줄여 외부 전송 없이 브라우저에서 생성함.

# 숫자로 보면
Apple M4 Max 동일 GPU, denoising 1스텝 중앙값(첫 스텝 · 로딩 · 컴파일 · 인코딩 · 디코딩 제외, Qwen-Image · Kandinsky · Wan은 양방향 평균). 마지막 행은 M4 개별 연산.

| 항목 | 이전 (PyTorch 2.14 MPS / ORT) | 이번 (Diffusers.js / 커널) | 출처 |
|---|---|---|---|
| Qwen-Image 2.1 Turbo (1024×1024, 4-bit GGUF, 1스텝) | 6.56s | 5.77s (1.14×) | 공식 블로그 |
| FLUX.3 Klein (1024×1024, 4-bit GGUF, 1스텝) | 4.20s | 3.56s (1.18×) | 공식 블로그 |
| DreamLite (1024×1024, bfloat16 체크포인트, 1스텝) | 280ms | 276ms (1.01×) | 공식 블로그 |
| Kandinsky ImageSR 2.0 (1024×1024 타일, 8-bit GGUF, 1스텝) | 3.83s | 3.77s (1.02×) | 공식 블로그 |
| Wan 2.1 + CausVid LoRA (480×832, 33프레임, float16, 1스텝) | 6.63s | 6.63s (1.00×) | 공식 블로그 |
| ACE-Step 1.5 XL Turbo (60초 곡, bfloat16 체크포인트, 1스텝) | 599ms | 593ms (1.01×) | 공식 블로그 |
| Bonsai Image (1024×1024, MLX 2-bit, 1스텝) | 미지원 | 2.76s | 공식 블로그 |
| Ideogram 4.6 (1024×1024, NF4, 1스텝) | 미지원 | 9.09s | 공식 블로그 |
| 기반 WebGPU 커널 207개 연산 809개 케이스 (Apple M4 vs ORT WebGPU) | 기준 (ORT) | 기하평균 2.57× (중앙값 1.90×) | 커널 블로그 |

# 주의할 점 / 한계
- 프리뷰(`@preview`)라 API가 바뀔 수 있어 `--save-exact` 고정이 권장됨. `SUPPORTED_MODELS` 검증 레포 외에는 동일 아키텍처도 거부됨.
- 첫 다운로드 3.6GB ~ 13.1GB이며 브라우저는 가용 GPU 메모리를 안 알려줘 대형 모델은 고사양 GPU가 필요함 (다운로드 ≠ peak 메모리).
- 호출당 1프롬프트 · 1출력 순차 실행(`await`)만 가능. 본체는 Apache 2.0(GGUF 디코더 MIT)이나 DreamLite · CausVid LoRA · Ideogram DMD2 LoRA는 비상업, Ideogram 4.6은 비상업 · gated(HF 토큰 필요)임.
- 수치 조건 : M4 Max · Chrome Dawn · `enable-unsafe-webgpu`(subgroup matrices 등 활성화, 끄면 느림) 자체 측정임. WebGPU `bfloat16` 미지원으로 Wan(양쪽 `float16`) 외엔 PyTorch `bfloat16` · Diffusers.js `float32` 연산임. Wan은 순서별 각 1회 앞섬(Diffusers.js 6.61s · 6.65s vs PyTorch 6.72s · 6.55s).
- 아직 확인 안 된 것 : NVIDIA · AMD 외장 GPU 및 모바일 속도, 플래그 해제 시 저하 폭, 모델별 peak VRAM은 원문에 없음.

# 정리
- `safetensors` · `GGUF` · `MLX` · `NF4`를 변환 없이 읽고, 257개 커널 기반으로 M4 Max 1스텝에서 PyTorch MPS 대비 1.00× ~ 1.18× 속도를 냄.
- 서버 · API 키나 프롬프트 전송 없이 이미지 · 영상 · 음악 생성을 웹 앱 · 데모에 붙일 때 써먹을 만함.

# 참고
- [Introducing Diffusers.js: local image, video and music generation in your browser](https://huggingface.co/blog/diffusersjs) — Hugging Face Blog
- [huggingface/diffusers.js](https://github.com/huggingface/diffusers.js) — GitHub
- [Diffusers.js AGENTS.md](https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md) — GitHub
- [Introducing @huggingface/kernels: 200+ WebGPU Kernels for Local AI](https://huggingface.co/blog/webgpu-kernels) — Hugging Face Blog
- [Diffusers.js Demo](https://huggingface.co/spaces/webgpu-kernels/diffusers.js) — Hugging Face Spaces
