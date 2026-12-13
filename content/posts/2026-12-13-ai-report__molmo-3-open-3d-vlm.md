---
weight: 222
title: "Molmo 3 — 4B · 8B 오픈 VLM에 네이티브 세그멘테이션과 3D 공간 이해를 묶는다"
date: 2026-12-13T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> Allen Institute for AI(Ai2)가 4B · 8B 오픈 VLM 한 모델에 3D 기하와 네이티브 세그멘테이션을 통합한 Molmo 3를 공개함 !

# 개요
- 무엇 : Ai2가 2026.12.03에 오픈 VLM Molmo 3(4B · 8B)와 학습 데이터 · 벤치마크를 공개함.
- 한 줄 정의 : Molmo 3는 Molmo 2의 일반 이미지 · 비디오 이해를 유지하며 3D 기하 · 네이티브 세그멘테이션 · 3D 검출 · 공간 추론을 단일 모델로 수행하는 오픈 VLM이다.
- 원문 : [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3)

# 그래서 도대체 뭔데 ?
- 기존 VLM은 이미지 묘사는 잘해도 거리 · 표면 방향 같은 3D 기하에 약함. 공간 데이터도 작업별로 쪼개져 있고 진전을 이룬 모델은 비공개였음.
- Molmo 3는 어텐션 포인팅 헤드를 확장해 마스크까지 직접 뽑고, 신규 데이터 11종과 2D-to-3D 증강으로 4B · 8B에 3D 능력을 통합함.
	- 💡 시각 그라운딩(Visual Grounding) : 자연어 질의 대상을 점 · 마스크 · 3D 박스로 집어내는 작업.
	- 💡 표면 법선(Surface Normal) : 표면 지점이 3D 공간에서 향하는 방향의 단위 벡터.

# 어떻게 동작하나 ?
1. 백본과 어텐션
	- Qwen3-4B-Instruct-2507(4B) · Qwen3-8B(8B)에 SigLIP 2와 2x2 풀링 커넥터를 결합함.
	- 같은 프레임 내 이미지 토큰 간 양방향 어텐션만 남기고 프레임 간은 제거해 처리량을 높임.
2. 포인팅과 네이티브 세그멘테이션
	- MolmoPoint의 3단계(patch · subpatch · 4x4 location) 키와 쿼리 내적으로 점을 찍음(subpatch · location 키는 3x3 합성곱 + SwiGLU MLP).
	- 거친 점을 찍은 뒤 같은 키의 `<SEG_MASK>` 쿼리를 RoPE로 정렬해 3.5픽셀 단위 소프트 마스크를 업샘플링 · 임계값 처리함. 이웃 8개 가중치(이미지당 1회)와 2단계 확산으로 경계를 보정함.
	→ 별도 디코더 없이 단일 VLM에서 점과 마스크를 출력함.
3. 깊이 입력과 거절 제어
	- RGB-D용 0.1m ~ 250m 255개 로그 빈과 유효 깊이 이진 채널을 선형층으로 ViT 피처에 더함.
	- 유효성 플래그(0 · 1)로 무효 지점(하늘 등)을 거르고 stop-pointing-class(기본 0.50)로 부재 거절을 제어함.
4. 데이터 구축과 2단계 학습
	- 30개 이상 원천을 점 단위 검증한 3종(DepthPoints · NormPoints · MultiViewPoints, 법선 중앙 각도 오차 0.79도)과 DoPoints · Molmo3-SR 등 신규 11종을 구축함.
	- 2D 예제에 무작위 3D 값을 붙이고 손실만 끄는 2D-to-3D 증강을 도입함(단일 태스크 어블레이션 제거 시 RefDet3D F1 67.7 → 48.0).
	- Stage 1(이미지 12.9M) → Stage 2(최대 128프레임 비디오 포함 390개 데이터셋, 고유 22.32M)로 학습함.
	→ 추론 시 2D 객체 찾기와 3D 박스 · 깊이 추정이 조합되고 일반 시각 이해도 유지됨.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 텍스트 좌표는 정밀도가 낮고 세그멘테이션은 외부 모델이 필요했음. 3D 데이터도 실내 · 주행 위주라 일반 이미지 3D 검출이 약했음.
- 이번 방식 : 포인팅 키 공유 `<SEG_MASK>`와 2단계 확산으로 마스크를 직접 뽑고, 2D-to-3D 손실 마스킹으로 일반 이미지 3D 그라운딩 · 검출을 확장함.
→ CrossPoint 외 저수준 3D 기하에서 프런티어 API 모델을 넘고, 공간 난도 높은 로봇 백본(VLA)도 동급 Qwen 모델을 앞섬.

# 숫자로 보면
비교 모델은 태스크별 프롬프트 · 사고 설정을 튜닝한 원문 기준임.

| 항목 | 비교 모델 (기준) | Molmo 3 | 출처 |
|---|---|---|---|
| Depth-Eval (17개 데이터셋, 1.25배 이내) | Gemini 4 Argon 62.0 / MoGe-2 63.9 | 8B 83.0 / 4B 83.6 | [Tech Report](https://allenai.org/papers/molmo3) |
| Normal-Eval (11.25도 이내, 응답 가능 지점) | Metric3D v2 72.4% / GPT-6 Astra 56.7% | 8B 74.7% (전체 75.4%, 응답 불가 지점 거절 88.2%) | [Blog](https://huggingface.co/blog/allenai/molmo3) |
| Distance-Eval (두 점 3D 거리, 1.25배 이내) | Gemini 4 Argon 58.3% / GPT-6 Astra 55.2% | 8B 76.0% / 4B 77.3% | [Tech Report](https://allenai.org/papers/molmo3) |
| 3D MVP-Eval (다중 시점 대응 + 거리, Loc. J) | GPT-6 Astra 12.3 / Gemini 4 Argon 7.1 | 8B 66.6 / 4B 65.7 | [Tech Report](https://allenai.org/papers/molmo3) |
| RefDet3D-Eval (참조 3D 검출, LET F1) | WildDet3D 28.7 / Claude Fable 5.2 22.6 | 4B 63.6 / 8B 61.7 | [Tech Report](https://allenai.org/papers/molmo3) |
| PixMoPoints-Eval2 세그멘테이션 (mIoU) | Falcon-Perception 51.6 / SAM 3 53.5 / Gemini 4 Argon 69.5 | 8B 68.7 / 4B 68.9 | [Tech Report](https://allenai.org/papers/molmo3) |
| 공간 추론 7개 벤치마크 평균 | Qwen3.8-27B 55.1 / Gemini 4 Argon 70.6 | 4B 64.5 / 8B 64.9 | [Tech Report](https://allenai.org/papers/molmo3) |
| RoboTwin 2.0 Hard (동일 OFT 헤드) | Qwen3.5-4B 16.3% / Qwen3-VL-4B-Instruct 9.3% | 4B 28.7% | [Tech Report](https://allenai.org/papers/molmo3) |
| RoboSPA-Spatial (동일 OFT 헤드) | Qwen3.5-4B 58.0% / Qwen3-VL-4B-Instruct 56.2% | 4B 62.8% | [Tech Report](https://allenai.org/papers/molmo3) |

- 실환경 DROID(4B 기반 Molmo3Bot-Img · 동일 데이터 · 과제당 10회)도 4과제 모두 MolmoBot-Img를 앞섬(10/10 vs 9/10 · 7/10 vs 5/10 · 7/10 vs 4/10 · 6/10 vs 3/10).

# 주의할 점 / 한계
- 긴 비디오 소폭 하락 : 장문 파인튜닝 생략과 프레임 간 양방향 어텐션 제거(계산량 절감) 영향임.
- 열세 구간(8B) : SACo/Gold 84.0 mIoU(SAM 3 92.2 · Gemini 4 Argon 90.6 · 보정 cgF1 39.9 → 45.0 vs SAM 3 55.2). NYUv2(67.8% vs Metric3D v2 77.2%) · Omni3D(32.1 vs LocateAnything3D 38.9) · 공간 추론 7개 평균(64.9 vs Gemini 4 Argon 70.6)도 밀림.
- 평가셋 · 데이터 : 신규 벤치마크 11종은 자체 구축, RefCOCO 파인튜닝 오염이 본문에 언급됨(Appendix D.8). RL 후학습은 미적용임.
- 코드 시차 : 학습 코드 · vLLM 공개를 안내했으나 2026.12.13 기준 GitHub(`allenai/molmo3`)는 `Code coming soon.` 상태임.
- 표기 · 미확인 : 모델명은 4B · 8B이나 Hugging Face 배지는 5B · 9B임. 추론 지연 · VRAM · 처리량 · 학습 GPU · 비용은 블로그 · 본문(1 ~ 6장)에 없음.

# 정리
- 4B · 8B 한 모델에 3D 기하 · 세그멘테이션 · 다중 시점 대응을 묶고도 일반 시각 이해를 유지(긴 비디오 소폭 하락 제외)하고, 공간 난도 높은 로봇 백본에서도 동급 Qwen을 앞섬.
- 로보틱스 · AR · 3D 복원 분야에서 별도 세그멘테이션 모델 없이 오픈 가중치 · 데이터로 3D 그라운딩을 연구 · 확장할 때 볼 만함. 코드 · vLLM은 GitHub 업로드를 먼저 확인해야 함.

# 참고
- [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3) — Hugging Face Blog (Allen Institute for AI)
- [Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model](https://allenai.org/papers/molmo3) — Allen Institute for AI Tech Report
- [allenai/molmo3](https://github.com/allenai/molmo3) — GitHub
- [Molmo3 Collection](https://huggingface.co/collections/allenai/molmo3) — Hugging Face
