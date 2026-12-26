---
weight: 234
title: "Lyria 4 — Song Plan과 구간 · 스템 편집으로 최대 5분 곡을 공동 제작한다"
date: 2026-12-26T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 음을 뽑기 전에 타임스탬프 Song Plan부터 짜고 구간 · 스템 단위로 고쳐 쓰는 Google DeepMind의 음악 공동 제작 모델 !

# 개요
- 무엇 : Google DeepMind가 2026.12.15 음악 생성 · 편집 모델 **Lyria 4**를 공개함.
- 한 줄 정의 : Lyria 4는 텍스트 · 오디오로 타임스탬프 구조 설계도를 먼저 짜고 최대 5분 길이의 48kHz 음악을 생성 · 편집하는 잠재 확산(latent diffusion) 모델이다.
- 원문 : [Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)

# 그래서 도대체 뭔데 ?
- 초기 AI 음악 모델은 프롬프트로 클립을 한 번 뽑고, 어긋나면 처음부터 다시 생성해야 했음.
- Lyria 4는 오디오를 타임스탬프 구간별로 분석해 악기 · 템포 · 전환 · 스타일 · 가사를 파악하고, 생성 전 Song Plan부터 짬. 이 구조를 유지한 채 멀티턴으로 원하는 부분만 고치는 **공동 제작(co-production)** 방식임.
	- 💡 Song Plan : 음원 생성 전 구간별 타임스탬프 · BPM · 악기 · 가사를 배치하는 구조화된 설계도.
	- 💡 Stem(스템) : 드럼 · 베이스 · 기타 · 건반 · 보컬 같은 개별 트랙 레이어.
	- 💡 Latent Diffusion(잠재 확산) : 원시 파형 대신 시간축 오디오 잠재 표현 공간에서 노이즈를 걷어내며 합성하는 기법.

# 어떻게 동작하나 ?
1. 아키텍처와 학습
	- Gemini 3 계열로 시간축 오디오 잠재 표현에 latent diffusion을 적용함.
	- Google TPU에서 JAX · ML Pathways로 학습함. 텍스트 캡션 오디오에 중복 제거 · 품질 · 안전 필터링 뒤 조건부 사전학습 → 지도 미세조정 → 인간 · 크리틱 피드백 강화학습을 거침.
	→ 사전학습부터 사후학습 · 출력 필터 · SynthID까지 안전 완화 절차가 전 단계에 통합돼 있음.

2. Song Plan 설계와 세부 제어
	- intro · build-up · verse · pre-chorus · chorus · bridge · instrumental · outro 구간의 BPM · 악기 · 가사를 미리 짬.
	- 50 ~ 200 BPM · `A minor` 조성 · `0:20` 드럼 진입 등 시점 지시가 가능함. 대부분 장르에서 보컬이 기본이라 연주곡은 `"instrumental only, no vocals"`를 넣어야 함.
	→ 초안부터 뼈대가 잡히고 생성 뒤에도 타임스탬프를 짚어 부분 수정할 수 있음.

3. 오디오 레퍼런스와 멀티턴 편집
	- 레퍼런스 편곡 : 단일 스템(드럼 · 기타 · 신스 · 보컬)을 고정해 편곡하거나, 허밍 · 5 ~ 20초 스타일 클립을 기준으로 곡을 만듦. 허밍 · 보컬 리프 → 악기, 악기 멜로디 → 보컬 변환도 지원함.
	- 구간 · 스템 · 장르 편집 : 특정 섹션이나 구간(예: `1:15` ~ `1:45` 브리지, 10초 이상 권장)만 재작업함. 프롬프트로 스템 분리 · 교체 · 추가와 멜로디 · 보컬 유지 장르 전환(Island Pop → R&B, 펑크 → K-pop)을 지원함.
	- 연장 · 번역 · 안전 : 10초 · 15초 모티프나 기존 곡을 최대 5분으로 늘리고, 음색 · 멜로디 · 리듬을 유지해 영어 · 스페인어 · 프랑스어 · 이탈리아어 · 포르투갈어 · 일본어 등 가사 번역을 지원함. 모든 출력에 비가청 SynthID 워터마크와 기존 콘텐츠 대조 필터가 적용됨.
	→ Google Flow Music에서는 편집 결과를 DAW 워크플로우로 내보낼 수 있음.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 텍스트 프롬프트로 원샷 클립을 뽑고, 어긋나면 처음부터 재생성.
- 이번 방식 : Song Plan을 앞단에 두고 레퍼런스 편곡과 부분 편집을 반복함. Lyria 3.5 대비 전반적 선호도 · 오디오 충실도 · 응집성이 개선됐고, 인간 평가에서 보컬 환각 · 발음 오류가 줄었음.
→ 단발 생성기에서 중간 구조를 붙잡고 반복 수정하는 편집형 모델로 넘어간 점이 핵심 차이임.

# 숫자로 보면
| 항목 | 기준 / 조건 | Lyria 4 | 출처 |
|---|---|---|---|
| 출력 곡 길이 | 생성 · 편집 지원 (기본 최대 3분) | 45초 ~ 약 5분 | [Model Card](https://deepmind.google/models/model-cards/lyria-4/) |
| 오디오 샘플레이트 | 렌더링 기준 | 48kHz | [DeepMind Blog](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/) |
| 템포 지정 범위 | 프롬프트 제어 | 50 ~ 200 BPM | [Prompt Guide](https://deepmind.google/models/lyria/prompt-guide/) |
| 스타일 레퍼런스 클립 | 기준 오디오 입력 | 5 ~ 20초 (최대 20초) | [DeepMind Blog](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/) · [Prompt Guide](https://deepmind.google/models/lyria/prompt-guide/) |
| 트랙 연장 | 모티프 · 훅 · 기존 곡 확장 | 최대 5분 (예: 10초 · 15초 모티프 확장) | [DeepMind Blog](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/) · [Prompt Guide](https://deepmind.google/models/lyria/prompt-guide/) |
| 권장 편집 구간 | 깔끔한 전환 기준 | 전체 섹션 또는 10초 이상 | [Prompt Guide](https://deepmind.google/models/lyria/prompt-guide/) |
| Lyria 3.5 대비 평가 | 음악 전문가와 설계한 프레임워크 (자동 · 인간) | 전반적 선호도 · 오디오 충실도 · 응집성 개선, 인간 평가에서 보컬 환각 · 발음 오류 감소 | [Model Card](https://deepmind.google/models/model-cards/lyria-4/) |

# 주의할 점 / 한계
- 음악 · 편집 한계 : 밀도 높은 믹스의 아주 짧은 국소 수정 · 세밀한 믹싱 · 복잡한 박자표 전환 · 긴 형식 곡의 전환 · 일부 언어의 미묘한 가사 발음은 개선 중임.
- 입력 · 정책 제약 : 텍스트 · 오디오만 지원(이미지 · 비디오 미지원). 보컬 업로드는 지역 · 안전 정책(미성년자 목소리 포함)에 따라 제한되며, 프롬프트의 아티스트명은 넓은 영감으로만 반영됨.
- 제공 채널 : 오픈 모델은 Magenta RealTime. Lyria 4는 Google Flow Music · Gemini API 및 Google AI Studio(기악 업로드만 지원 / 보컬 추후 예정) · Gemini for business(API 프라이빗 프리뷰) · Gemini 앱(대상 Google AI Ultra 얼리 프리뷰 / 편집 · 확대 출시 수개월 내 예정) · YouTube Dream Track(Shorts 출시 중 / Studio 추후 예정)으로 제공됨.
- 평가 · 미공개 : Lyria 3.5 대비 결과는 자체 정성 평가뿐이며 승률 · MOS 등 정량 수치, 파라미터 수 · 세부 코덱 · 추론 지연 · API 과금 · 한국어 가사 번역 여부는 원문에 없음. (Frontier Safety는 Gemini 3.1 Pro · Gemini 3.7 Flash 평가 바탕.)

# 정리
- Lyria 4는 타임스탬프 Song Plan으로 원샷 음악 생성을 멀티턴 구간 · 스템 · 가사 편집으로 확장한 모델임.
- 녹음 리프로 편곡해 DAW 워크플로우로 넘길 제작자(Google Flow Music)나 기악 업로드 기반 편집을 붙일 개발자(Gemini API)가 써볼 만함. 단, API 보컬 업로드는 추후 예정이고 정량 벤치마크는 미공개임.

# 참고
- [Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/) — Google DeepMind Blog
- [Lyria 4 - Model Card](https://deepmind.google/models/model-cards/lyria-4/) — Google DeepMind
- [Lyria 4](https://deepmind.google/models/lyria/) — Google DeepMind
- [How to create effective prompts with Lyria](https://deepmind.google/models/lyria/prompt-guide/) — Google DeepMind
