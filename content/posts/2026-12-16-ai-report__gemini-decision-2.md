---
weight: 226
title: "Gemini Decision 2 — 출력 토큰 없이 256K 멀티모달 입력을 단일 패스로 판단한다"
date: 2026-12-16T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 텍스트를 한 단어씩 생성하는 대신 단일 prefill 패스로 최대 1,000개 질문을 동시 채점하는 멀티모달 결정 모델이 2세대로 올라왔음 !

# 개요
- 무엇 : Google DeepMind가 2026.12.15에 의사결정 모델 `gemini-decision-2`를 공개함 (Google AI Studio 제공, Gemini for business 퍼블릭 프리뷰).
- 한 줄 정의 : Gemini Decision 2는 텍스트 · 이미지 · 오디오 · 비디오 · PDF와 고정 질문을 받아 출력 토큰 0으로 보정된 확률을 반환하는 멀티모달 결정 모델이다.
- 원문 : [Gemini Decision 2: A frontier decision model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)

# 그래서 도대체 뭔데 ?
- 일반 생성형 LLM은 분기 하나에도 텍스트를 생성 · 파싱해야 함.
- Decision 2는 생성 없이 공유 입력과 질문을 한 번에 연산해 보정 확률과 `confidence`를 돌려줌.
	- 💡 결정 모델 : 자유 텍스트 대신 고정 질문에 보정 확률을 반환하는 모델.
	- 💡 보정 확률 : 예측 확률을 실제 정답 빈도와 맞춘 값으로 임계값 분기에 바로 씀.
- 2026년 11월 API 출시 후 Google 내부 · 외부에서 300억 건 이상 채점했고, 2세대는 같은 가격($0.10 / 1M 입력 토큰)에 정확도 · 속도를 끌어올림.

# 어떻게 동작하나 ?
1. 공유 입력 전달 (`input`)
	- 텍스트 · JSON · 이미지 · 오디오 · 비디오 · PDF를 묶음(입력 + 질문 합산 262,144 토큰 · base64 100MB(PDF 50MB) · HTTPS URL 15MB · Files API · 공개 YouTube 비디오).
	→ 오디오는 별도 STT 없이, PDF는 텍스트 · 표 · 차트 · 레이아웃을 그대로 판단함.
2. 단일 prefill 병렬 채점 (`questions`)
	- 1 ~ 1,000개 질문을 단일 패스로 병렬 채점함. 질문 간 어텐션이 없어 지연 증가가 거의 없고 공유 입력은 1회만 과금됨.
	→ 출력 · 가변 사고(thinking) 토큰 비용 0.
3. 3종 확률 · 신뢰도 반환 (`answers`)
	- `noul` : Yes/No 참 확률(0 ~ 1) · `confidence`.
	- `choice` : 2 ~ 255개 보기의 최상위 선택지 · 분포(합 1) · `confidence`. 키는 UTF-8 알파벳순 정렬(JSON 순서 무관, 동률 시 앞선 키).
	- `score` : 2 ~ 255단계(2 ~ 10 권장, 0부터)의 확률 가중 평균 · 분포 · `confidence`.
	→ 답으로 액션을 정하고 `confidence`로 자동 처리 · 사람 검토를 분기함.

# 기존이랑 뭐가 다른가 ?
- 일반 생성형 LLM : 판단마다 텍스트를 생성 · 파싱해 지연과 취약한 파싱 로직이 붙고, 출력 · 사고 토큰 비용이 따로 듦.
- Decision 1 : 출력 0은 같지만 `noul`이 0.01 ~ 0.99로 제한됐고 `score` 신뢰도도 `max(probabilities.values())`만 쟀음.
- Decision 2 :
	- `noul`을 0 ~ 1 전체(예: 0.004, 0.997)로 확장함.
	- `score`에 밀집도 기반 spread-aware confidence를 써 0 ~ 5 척도의 2 · 3점 50/50과 0 · 5점 50/50(기존 둘 다 0.5)을 구분함.
	- Artificial Analysis Decision Index 79점(+13점, 공동 1위), end-to-end 지연 120 ~ 170ms.
→ 디코딩 없는 단일 패스라 속도 · 비용이 달라짐. Google 내부는 기존 분류기 · 생성형 검증 대신 YouTube 추천 품질 평가와 Google Shopping 10개 이상 조건 오퍼 선별에, 외부 얼리 액세스 팀은 복합 문서 정책 검사와 별도 STT 없는 통화 평가 · 라우팅에 씀.

# 숫자로 보면
| 항목 | 이전 (Decision 1) | 이번 (Decision 2) | 출처 |
|---|---|---|---|
| Artificial Analysis Decision Index | 원문에 없음 | 79점 (공동 1위, 이전 대비 +13점) | DeepMind 블로그, OpenRouter |
| Decision Index Brier Score (낮을수록 보정 우수) | 원문에 없음 | 0.140 (When2Call 0.030, HLE-MultiChoice 0.270) | OpenRouter (Artificial Analysis) |
| End-to-end API 지연 | ms 원문에 없음 (Decision 2보다 느림) | 120 ~ 170ms (직접 API) / OpenRouter 3일 P50 0.24s(AI Studio) · 0.26s(Vertex) | DeepMind 블로그, OpenRouter |
| 입력 / 출력 가격 (1M 토큰당) | $0.10 / $0 | $0.10 / $0 (출력 토큰 0) | DeepMind 블로그, AI Studio |
| 컨텍스트 / 요청당 질문 한도 | 262,144 토큰(입력 + 질문 합산) / 최대 1,000개 | 262,144 토큰(입력 + 질문 합산) / 최대 1,000개 | AI Studio Decisions API 문서 |
| `noul` 확률 범위 | 0.01 ~ 0.99 | 0 ~ 1 전체 | AI Studio Decisions API 문서 |
| PDF 계약서 스캔 데모 | 원문에 없음 | PDF 100건 1초 미만 (서명 97건 · 미서명 3건) | DeepMind 블로그 |

# 주의할 점 / 한계
- 드롭인 불가 : `noul`이 0 ~ 1로 넓어져 `[0.01, 0.99]` 파서 검사를 빼야 하고, 확률 분포 · `score` 신뢰도 변경으로 질문 유형별 임계값 재보정이 필수임.
- 배치 패킹 변동 : 다중 질문 구성이 바뀌면 unaligned batch packing으로 수치가 미세하게 달라져 운영 배치 그대로 보정해야 함.
- 미지원 기능 : Context caching · Batch API · Flex / Priority 미지원(반복 입력 전액 과금). 생성 · Thinking · Function calling · Structured outputs 불가.
- API · 입력 · PDF : `v1beta` Decision 모델 전용, `instructions`는 텍스트만 허용. `gs://` · 대화 히스토리 · `thought` · `tool-call` 미지원. PDF는 이미지 · 텍스트가 함께 과금돼 `"low"`(이미지 약 266 토큰/페이지, 기본 `"medium"` 약 520)로 줄이며 비디오 · PDF `ultra_high`는 HTTP 400.
- 보안 · 데이터 : 사용자 입력의 분류 유도 대비 고위험 작업엔 사람 검토 · 2차 검증 권장. AI Studio 무료 티어는 제품 개선에 데이터 사용(유료 미사용), OpenRouter EU 라우팅 미지원.
- 수치 조건 · 미확인 : 120 ~ 170ms는 DeepMind 발표 기준(입력 크기 · 백분위수 미공개). 파라미터 수 · 내부 구조 · Decision 1 지연 · 원점수 · 공동 1위 모델은 원문에 없음.

# 정리
- 출력 0 · 동일 가격($0.10 / 1M 입력 토큰)으로 256K 멀티모달 정확도 · 속도 · `score` 신뢰도를 개선함.
- 에이전트 도구 라우팅 · RAG 재정렬 · 대량 PDF 점검 · 별도 STT 없는 통화 평가처럼 빠르고 싼 대량 분기에 써먹을 만함.

# 참고
- [Gemini Decision 2: A frontier decision model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/) — Google DeepMind Blog
- [Decisions API Documentation](https://aistudio.google.com/docs/decisions-api) — Google AI Studio
- [Gemini Decision 2 Model Page](https://aistudio.google.com/docs/models/gemini-decision-2) — Google AI Studio
- [Google: Gemini Decision 2 - API Pricing & Benchmarks](https://openrouter.ai/google/gemini-decision-2) — OpenRouter
