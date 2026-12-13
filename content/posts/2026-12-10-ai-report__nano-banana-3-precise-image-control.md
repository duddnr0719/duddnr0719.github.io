---
weight: 224
title: "Nano Banana 3 — 마스크 편집 · 레이어 분해 · 편집 가능 SVG를 한 이미지 API로 묶는다"
date: 2026-12-10T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 평면 이미지를 통째로 다시 뽑는 대신 마스크 편집 · RGBA 레이어 분해 · 편집 가능 SVG까지 한 API로 묶은 이미지 모델이다 !

# 개요
- 무엇 : Google DeepMind가 2026.12.08 Nano Banana 3(`gemini-nano-banana-3`)를 공개함 (Cloud 기업용 API · 개발자 가이드는 2026.12.09 게시).
- 한 줄 정의 : Nano Banana 3는 객체 분리 · 마스크 편집 · 레이어 분해 · 편집 가능 SVG · 8K 업샘플링을 한 워크플로우로 묶은 모델이다.
- 원문 : [Nano Banana 3 brings precise creative control to your images](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)

# 그래서 도대체 뭔데 ?
- 일부만 바꾸려고 처음부터 다시 생성하지 않고 원하는 부분만 편집함.
- 공간 이해로 객체 · 피사체를 픽셀 경계로 분리해 대상만 수정하고 나머지를 유지함.
- 투명 RGBA 레이어나 편집 가능 SVG로 내보내 재호출 없이 후편집함.
	- 💡 레이어 분해 : 배경 · 투명 RGBA 전경 · 텍스트 레이어로 나누고 가려진 배경까지 채움.
	- 💡 편집 가능 레이어드 SVG : 편집 가능 텍스트 · 이름 지정 레이어 · base64 래스터와 미리보기 PNG를 반환.
	- 💡 Interactions API : `google-genai` SDK에서 멀티턴 세션을 서버에 유지하는 API (기존 `generateContent` 연동도 동작).

# 어떻게 동작하나 ?
1. 마스크 편집
	- `reference_type="mask"`(흰색 편집 · 검은색 유지)와 `base_image`를 쌍으로 넘기며 경계 픽셀은 블렌딩용으로 일부 조정됨. 스케치 · 박스 소프트 마스크도 지원함.
	→ 픽셀 고정은 바이너리, 주변 블렌딩은 소프트 마스크를 씀.
2. 레이어 분해 · 장면 연동 SVG
	- 프롬프트 지시 후 `interaction.steps`의 `model_output` 이미지 블록에서 RGBA 레이어를 꺼냄.
	- API · Google Flow의 SVG는 편집 가능 텍스트 · 래스터와 조명 · 반사/굴절 · 3D 그림자 · 곡면 라벨을 연동함.
	→ 문구 수정 · 현지화를 재호출 없이 처리함.
3. 추론 · 검색 · 멀티모달 입력
	- `thinking_level`(`high` · `medium` · `minimal`) · `thinking_summaries="auto"`로 추론을 제어하고 `GoogleSearch`(`web_search` · `image_search`)로 검색을 연동함.
	- 다중 참조 이미지와 YouTube · Cloud Storage · base64 비디오를 입력받음.
	→ 최신 사실 · 랜드마크 · 브랜드 에셋 · 영상 프레임 합성이 가능함.
4. 투명 배경 · 8K 업샘플링 · GCS 저장
	- `background="transparent"`(PNG 또는 MIME 미지정)로 투명 배경을 보장하고 14종 종횡비 · 커스텀 WxH(`aspect_ratio` 생략)를 지원함.
	- 네이티브 1K · 2K 외 `task="upscale"`로 2K/4K/8K 업샘플링을 제공하고 8K PNG는 `delivery="uri"` · `gcs_uri`로 GCS에 저장함 (SynthID · C2PA 자동 삽입).
	→ 8K PNG를 base64 대신 GCS로 바로 넘김.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 평면 이미지라 일부만 고쳐도 처음부터 다시 생성하거나 재호출해야 했고 투명 배경 · 레이어 분리 후처리가 필요했음.
- 이번 방식 : 마스크 편집 · 투명 배경 · RGBA 레이어 · 편집 가능 SVG · 8K 업샘플링 · 서버 세션 유지를 한 API로 통합함.
→ 부분 수정 · 문구 교체 시 재호출과 후처리를 줄임.

# 숫자로 보면
아래 평가 수치는 DeepMind 자체 평가(Nano Banana 3 · 2.1은 Thinking 모드)이고 마지막 행 단가만 Google Cloud 블로그 출처임.

| 항목 (평가 조건) | Nano Banana 2.1 (Thinking) | GPT-Image-2.5 Sunburst | Nano Banana 3 (Thinking) | 출처 |
|---|---|---|---|---|
| Precise Edit Score (Image Editing AR, 0 ~ 1) | 0.701 | 0.794 | 0.824 | DeepMind Model Page |
| Agentic Thinking (Text-to-Image AR, 0 ~ 1) | 0.201 | 0.450 | 0.601 | DeepMind Model Page |
| Transparency (Text-to-Image AR, 0 ~ 1) | 0.429 | 0.922 | 0.930 | DeepMind Model Page |
| World Knowledge (Text-to-Image AR, 0 ~ 1) | 0.600 | 0.738 | 0.776 | DeepMind Model Page |
| Text Rendering (Text-to-Image AR, 0 ~ 1) | 0.592 | 0.652 | 0.716 | DeepMind Model Page |
| Layer Decomposition (Image Editing Elo) | 미표기 | 997 | 1109 | DeepMind Model Page |
| Layered SVG (Text-to-Image Elo) | 미표기 | 994 | 1093 | DeepMind Model Page |
| Mask/Ink-Based Editing (Image Editing Elo) | 972 | 1065 | 1072 | DeepMind Model Page |
| Character / Product Consistency (Image Editing Elo) | 960 / 979 | 1016 / 1003 | 1053 / 1053 | DeepMind Model Page |
| Color / Font Control (Text-to-Image Elo) | 879 / 926 | 1146 / 1045 | 1033 / 1034 | DeepMind Model Page |
| Visual Design (Text-to-Image Elo) | 993 | 1012 | 1015 | DeepMind Model Page |
| Stylization (Image Editing Elo) | 1098 | 970 | 1040 | DeepMind Model Page |
| 1K 이미지 API 단가 | $0.034 | 미표기 | $0.034 | Google Cloud Blog |

- AR(0 ~ 1)에서 2.1 대비 Transparency(0.429 → 0.930) · Agentic Thinking(0.201 → 0.601) · World Knowledge(0.600 → 0.776) 상승폭이 가장 큼.
- Layer Decomposition(1109 vs 997) · Layered SVG(1093 vs 994)는 Sunburst를 앞섬.
- Color Control(1033 vs 1146) · Font Control(1034 vs 1045)은 Sunburst보다 낮고 Stylization(1040 vs 1098)은 2.1보다 하락함.

# 주의할 점 / 한계
- 바이너리 마스크 제약 : base image와 픽셀 해상도가 같은 무손실 PNG만 허용, 투명 base image 미지원. 턴당 1쌍 제한, 2K 이하 편집 후 업샘플링 권장.
- 8K 업샘플링 : 최소 약 2K 입력이 필요하며 2K 입력에서 올릴 때 가장 선명함.
- 평가 · 데모 조건 : 자체 평가(Nano Banana 3 · 2.1은 Thinking 모드), 파트너 인용(8K 약 1분 · 4K 렌더 30% 단축)은 비교 기준 미기재. 인터랙티브 데모는 사전 생성 출력 시뮬레이션임.
- 제품별 차이 : 편집 가능 SVG는 API · Google Flow에서 제공하는 등 제품별 지원 범위가 다름.
- 아직 확인 안 된 것 : 아키텍처 · 파라미터 수 · 학습 데이터 · 2K/4K/8K 단가 · 평가셋 규모 · AR 산출식은 원문에 없음.

# 정리
- Nano Banana 3는 마스크 편집 · RGBA 레이어 · 편집 가능 SVG · 8K 업샘플링을 한 API로 묶은 모델이며 1K 단가는 전작과 같은 $0.034다.
- 카탈로그 합성 · 문구 현지화 · 투명 에셋 제작을 지원하지만 자체 평가에서 Color · Font Control은 Sunburst보다, Stylization은 2.1보다 낮음.

# 참고
- [Nano Banana 3 brings precise creative control to your images](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/) — Google DeepMind Blog
- [Nano Banana 3 Model Page](https://deepmind.google/models/nano-banana/nano-banana-3) — Google DeepMind
- [Devs guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) — Google Cloud Blog
- [Announcing Nano Banana 3](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) — Google Cloud Blog
