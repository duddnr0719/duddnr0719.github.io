---
weight: 229
title: "Gemini Live 1 · Gemini Live Duplex 1 — 3개 연속 스트림으로 보고 듣고 말하기를 동시에 처리한다"
date: 2026-12-21T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 보고 · 듣고 · 말하기를 턴 교대 없이 3개 연속 스트림으로 동시에 돌리는 full-duplex 모델과 LiveAV-Bench를 공개함 !

# 개요
- 무엇 : Google DeepMind가 2026.12.16에 실시간 오디오-비주얼 모델 `Gemini Live 1` · `Gemini Live Duplex 1`과 `LiveAV-Bench`를 공개함.
- 한 줄 정의 : `Duplex 1`은 카메라 · 화면을 보며 듣고 말하는 Google DeepMind의 첫 full-duplex 모델, `Live 1`은 70개 이상 언어 프로덕션 음성 에이전트 모델이다.
- 원문 : [공식 블로그](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)

# 그래서 도대체 뭔데 ?
- 기존 음성 AI는 턴 교대 구조라 "mm-hmm" 같은 맞장구(backchannel)에도 끊기고 바뀐 화면을 못 따라감.
- `Gemini Transcribe 1` 네이밍 체계를 적용하고 역할을 둘로 나눔.
	- `Duplex 1` (`gemini-live-duplex-1`) : 주로 영어 최적화 · 64K 입출력 · 실시간 오디오-비주얼 협업용.
	- `Live 1` (`gemini-live-1`) : 70개 이상 언어 · 128K 입력 / 64K 출력 · 글로벌 에이전트 · 모바일 Gemini 앱용.
- 둘 다 2,000개 이상 음성 · 암묵적 컨텍스트 캐싱(캐시 입력 95% 할인) 지원, 비가청 `SynthID` 워터마크 적용.
	- 💡 full-duplex : 송수신이 동시에 흐르는 양방향 구조.
	- 💡 backchannel : 듣고 있다는 신호로 넣는 짧은 맞장구.

# 어떻게 동작하나 ?
1. 3개 트랙 병렬 스트리밍 (`Duplex 1`)
	- 사용자 비디오 · 오디오 · 모델 발화를 단일 연속 스트림으로 처리함.
	→ 말하면서 보고 들어 맞장구엔 말을 잇고, 오류 · 장면 변화엔 먼저 끼어듦.
2. API · 연동
	- `Duplex 1`은 Live Interactions API(WebRTC · WebSocket)로 비동기 도구 호출 · Google Search grounding 지원.
	- `Live 1`은 다단계 함수 호출 중 상투어를 피하고 LiveKit · Pipecat · Agora · Vercel 등과 연동됨.
3. 평가 (`LiveAV-Bench`)
	- 542개 영상 · 861개 테이프(16.4시간 · 1,944개 모멘트 · 13개 시나리오)에 16kHz PCM(64ms) · 1 FPS JPEG(긴 변 768px 이하)로 3개 축과 `LiveAV index`를 채점함.
	→ 하네스(Apache 2.0) · 15개 테이프(CC BY 4.0) 공개, 846개는 비공개 유지.

# 기존이랑 뭐가 다른가 ?
- 이전 (턴 기반) : 발화 후 직전 스냅샷으로 답함. 버퍼 절단으로 중단은 빠르지만 맞장구 · 옆 대화 · 배경에 끊기거나 반응함.
- 이번 (`Duplex 1`) : 3개 스트림 병렬 처리로 맞장구 유지 97.0(턴 기반 19.3 ~ 53.6), 옆 대화 · 배경 무시 86.0(0.0 ~ 39.3)임.
→ 빠른 응답(0.6초) · 음향 양보 방식이라 멈춤 대기 · 중단 속도에 트레이드오프가 생김.

# 숫자로 보면
- 블로그 : `Artificial Analysis Speech-to-Speech Index` 1위(`Duplex 1`) · 3위(`Live 1`), `Hume Real World VoiceEQ` 두 모델 선두.
- `Full-Duplex-Bench v1.5`(4개 과제 평균) 88.4% 1위(`Duplex 1`), `Sierra Tau-Bench 3.0 Voice` 이전 모델 79.2% → `Live 1` 88.0%(+8.8pp).
- `LiveAV-Bench` : Gemini 2종 `thinking_level=medium` · `Live 1 (PV)` proactive video · `GPT-Realtime-2.1` `image_detail=low`.
	- 💡 TTFA : 발화 종료 후 첫 음성까지의 지연.

| 모델 | Natural (40%) | Smart (40%) | Fast (20%) | LiveAV Index | TTFA 중앙값 / p90 | 출처 |
|---|---|---|---|---|---|---|
| Gemini Live Duplex 1 | 75.2 | 62.3 | 93.2 | 72.8 | 0.6초 / 1.0초 | LiveAV-Bench 논문 |
| Gemini Live 1 (PV) | 60.2 | 63.7 | 88.7 | 66.6 | 0.8초 / 1.2초 | LiveAV-Bench 논문 |
| Qwen3.8-Omni | 44.9 | 45.4 | 58.4 | 47.6 | 1.6초 / 2.4초 | LiveAV-Bench 논문 |
| GPT-Realtime-2.1 | 48.7 | 51.0 | 37.6 | 47.1 | 2.2초 / 4.1초 | LiveAV-Bench 논문 |

| 세부 항목 (LiveAV-Bench) | Duplex 1 | Live 1 (PV) | Qwen3.8-Omni | GPT-Realtime-2.1 | 출처 |
|---|---|---|---|---|---|
| 맞장구 중 발화 유지 | 97.0 | 53.6 | 19.3 | 35.7 | LiveAV-Bench 논문 |
| 발화 중 옆 대화 · 배경 무시 | 86.0 | 39.3 | 0.0 | 8.4 | LiveAV-Bench 논문 |
| 문장 멈춤 대기 (0.7 ~ 3.7초) | 62.0 | 67.8 | 77.7 | 91.7 | LiveAV-Bench 논문 |
| 끼어들기 중단 (중앙 중단 시간) | 64.0 (1.11초) | 99.7 (0.24초) | 89.3 (0.75초) | 93.4 (0.36초) | LiveAV-Bench 논문 |
| 시각 질문 정답 | 72.7 | 77.2 | 53.9 | 60.8 | LiveAV-Bench 논문 |
| 선제 시각 반응 (Proactivity) | 29.3 | 22.7 | 0.4 | 0.7 | LiveAV-Bench 논문 |

# 주의할 점 / 한계
- full-duplex 트레이드오프 : `Duplex 1`은 멈춤 대기(62.0) 최하위, 끼어들기 중단도 중앙 1.11초로 `Live 1 (PV)`(0.24초)보다 느림.
- 선제 시각 반응 병목 : 타사 2종 API는 선제 트리거가 없어 0.4 ~ 0.7. Gemini 2종도 조용할 때 66.7에서 모델 발화 중 알림 20.8 ~ 22.9 · 화면 변화 반영(visual steering) 1.7 ~ 11.9 · 사용자 발화 중 0.0 ~ 8.8로 급락.
- 모델 카드 제약 : `Duplex 1`은 주로 영어(타 언어 품질 변동) · 64K 입력이라 `Live 1`(128K · 70개 이상 언어)보다 좁음. 둘 다 지식 기준일 2025.01, 지연 · 타임아웃 · 확장 시 토큰 증가 가능.
- 기반 표기 : 블로그는 `Gemini 4 Live` 기반, 모델 카드는 `Gemini 3 Pro` + `Gemini 4 Hydrogen` 확장으로 표기함.
- 벤치마크 조건 : 자체 벤치마크(judge-인간 일치율 78.6% vs 인간 간 79.8%, 저자 검증상 자기 편향 없음). 영어 전용 · 주변 소음 없는 합성 음성 · 고정 테이프 · 1 FPS · 유럽 단일 클라이언트 RTT 미차감.
- 아직 확인 안 된 것 : 파라미터 수 · 내부 퓨전 구조 · 학습 데이터 · 토큰당 단가 · `Artificial Analysis` · `VoiceEQ` 세부 점수는 원문에 없음.

# 정리
- `Duplex 1`은 3개 스트림으로 맞장구 · 배경 처리와 0.6초 TTFA에서 턴 기반을 앞섰고, `LiveAV-Bench`는 멈춤 대기 · 선제 시각 반응 한계를 드러냄.
- 다국어 에이전트는 70개 이상 언어 · 128K 입력의 `Live 1`, 영어 오디오-비주얼 협업 시험은 `Duplex 1`과 `LiveAV-Bench` 하네스가 대상임.

# 참고
- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/) — Google DeepMind Blog
- [Gemini Live Duplex 1 - Model Card](https://deepmind.google/models/model-cards/gemini-live-duplex-1) — Google DeepMind Model Card
- [Gemini Live 1 - Model Card](https://deepmind.google/models/model-cards/gemini-live-1) — Google DeepMind Model Card
- [LiveAV-Bench: Evaluating Real-Time Audio-Visual Full-Duplex Assistants](https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/liveav-bench__evaluating_real-time_audio-visual_full-duplex_assistants.pdf) — Google DeepMind Paper
- [LiveAV-Bench Harness & Scorer (GitHub)](https://github.com/google-deepmind/liveav_bench) — 논문 기재 오픈소스 하네스 (Apache 2.0)
- [LiveAV-Bench Public Showcase (Hugging Face)](https://huggingface.co/datasets/google/liveav-bench) — 논문 기재 공개 쇼케이스 (15개 테이프, CC BY 4.0)
