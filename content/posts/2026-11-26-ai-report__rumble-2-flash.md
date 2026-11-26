---
weight: 207
title: "Rumble-2-Flash — GOLD 온폴리시 증류로 40개 이상 언어를 전사하는 0.5B 오픈 음성 모델"
date: 2026-11-26T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 0.5B 오픈 음성 인식 모델이 토크나이저 정렬 증류(GOLD)로 30B급 콜센터 정확도와 풀배치 7,000 RTFx 이상 처리량을 끌어냈다 !

# 개요
- 무엇 : Reson8이 2026.11.18 Apache 2.0 라이선스의 0.5B 다국어 음성 인식 모델 `Rumble-2-Flash` 가중치를 공개함.
- 한 줄 정의 : `Rumble-2-Flash`는 `Qwen3-ASR` 아키텍처에 대형 모델 `Rumble-2`를 GOLD 온폴리시 증류로 학습해 40개 이상 언어를 전사하는 오픈 ASR 모델이다.
- 원문 : [Rumble-2-Flash: an open 0.5B speech model for 40+ languages](https://huggingface.co/blog/rumble-2-flash)

# 그래서 도대체 뭔데 ?
- 정확도가 떨어지지 않는 최소 크기를 시험하며 Reson8의 대형 프로덕션 모델 `Rumble-2`를 0.5B로 증류한 오픈 음성 모델임.
- 기존 `Qwen3-ASR` 아키텍처를 그대로 써서 별도 포크나 `trust_remote_code` 없이 Transformers · vLLM에 바로 올라감.
- 온폴리시 증류와 GOLD를 결합해 3 ~ 60배 큰 모델과 경쟁하는 정확도를 뽑았음.
	- 💡 온폴리시 증류 : 학생이 오디오를 직접 전사하면 교사가 매 토큰의 다음 확률 분포를 제시해 따라가게 학습하는 방식.
	- 💡 GOLD : 교사 · 학생 토크나이저가 다를 때 분할이 어긋난 토큰을 병합해 비교 단위를 맞추는 증류 기법.
	- 💡 RTFx : 오디오 길이 대비 전사 속도 배수(7,000 RTFx면 1시간 오디오를 약 0.5초 만에 처리함).

# 어떻게 동작하나 ?
1. `Qwen3-ASR` 아키텍처 채택
	- `config.json` 기준 `bfloat16` 모델로 인코더 18레이어(`d_model` 896 · 128멜 빈), 디코더 14레이어(`hidden_size` 1024 · 헤드 16 · KV 8 · 어휘 99,630) 구성임.
	→ 커스텀 코드 없이 표준 Transformers와 `vllm serve`에서 공개 첫날부터 바로 돌아감.
2. `Rumble-2` 기반 온폴리시 증류
	- 교사 전사문 대신 0.5B 학생이 직접 전사하고 교사(`Rumble-2`)가 토큰별 다음 확률 분포로 지도함.
	→ 클립당 점수 1개가 아닌 토큰 단위로 학생 출력의 오류를 바로잡음.
3. GOLD로 이종 토크나이저 정렬
	- 교사와 달라진 토크나이저(`Qwen3-ASR` 어휘 99,630)는 GOLD가 분할 어긋난 토큰을 병합해 묶고, 공통 어휘는 직접 · 나머지는 정렬된 확률값으로 비교함.
	→ 기존 서빙 호환을 유지한 채 토크나이저가 다른 교사 모델을 증류함.
4. 채팅 템플릿으로 출력 제어
	- `chat_template_kwargs`나 `apply_chat_template`으로 `language`(미지정 시 자동 감지 · 지정 시 강제) · `digits`(기본 `true`) · `filler`(기본 `false`) · `verbatim`(기본 `true`) 옵션을 넘김.
	→ 언어 강제 · 숫자/문자 표기 · 추임새("um" · "uh") · 반복 축약을 추론 요청에서 제어함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 교사 전사문 학습은 학생이 낸 오류를 바로잡기 어렵고, 일반 온폴리시 증류는 토크나이저가 같아야 해 기존 오픈 아키텍처를 쓰기 어려웠음.
- 이번 방식 : `Qwen3-ASR` 구조를 그대로 써 Transformers · vLLM 호환을 유지하고, 토크나이저 불일치는 GOLD로 풀었음.
→ 같은 계열인 `Qwen3-ASR 0.6B`(8.7% WER)보다 작은 0.5B로 AppTek 콜센터 WER을 7.86%까지 낮춤.

# 숫자로 보면
| 항목 | 비교군 | Rumble-2-Flash (0.5B) | 출처 |
|---|---|---|---|
| AppTek 콜센터 WER (14개 악센트 · 302.1시간 화자 분리 채널 · AppTek 채점 스크립트) | `Qwen3-ASR 0.6B` 8.7% | 7.86% | Hugging Face Blog · AppTek 카드 |
| AppTek 콜센터 WER (동일 조건) | `NVIDIA Nemotron 3.5 Transcribe` (30B · 60배 크기) 7.78% | 7.86% | Hugging Face Blog |
| AppTek 콜센터 WER (동일 조건) | `Qwen3-ASR 1.7B` 7.4% | 7.86% | Hugging Face Blog |
| Open ASR Leaderboard 다국어 9개 언어 평균 (H200 · vLLM · v1.16.1) | `Meta omniASR-LLM 7B`(원문 표기 15배 크기) · `Whisper large-v3` (수치 미기재) | 6.96% (중국어 CER 포함 · 두 모델보다 앞섬) | Hugging Face Blog · 모델 카드 |
| Open ASR Leaderboard 영어 평균 WER / 속도 (H200 · vLLM · v1.16.1 · 공개 7개 + Private 2개) | — | 6.60% / 6,338 RTFx (공개 스플릿 최대 `SPGISpeech` 7,308 RTFx) | 모델 카드 |
| Open ASR Leaderboard 영어 스플릿 범위 (동일 조건) | — | 최저 `VoxPopuli` 2.43% · 최고 `Private (conversational)` 13.14% | 모델 카드 |
| Open ASR Leaderboard 다국어 언어별 범위 (동일 조건) | — | 최저 스페인어 3.73% · 중국어(CER) 6.56% · 최고 힌디어 14.11% | 모델 카드 |

# 주의할 점 / 한계
- 배치 의존 속도 : 7,000 RTFx 초과는 `H200` + `vLLM` 풀배치 대형 스플릿(`SPGISpeech` 7,308 RTFx) 기준임. 스플릿에 따라 `URGENT24`(3,314 RTFx)처럼 절반 아래로 떨어져 배치가 얼마나 차는지에 좌우됨.
- 자유 대화 · 언어 편차 : 영어 대본형(`Private (scripted)` 3.71%)과 달리 자유 대화(`Private (conversational)` 13.14%) · `URGENT24`(10.25%) · `AMI`(9.24%)는 WER이 높고, 다국어도 9개 언어만 집계됐으며 힌디어(14.11%)처럼 편차가 큼.
- AppTek 벤치마크 조건 : 데이터셋 카드 기준 실제 통화가 아닌 VoIP 역할극(기기 노트북 53% · 휴대폰 42% · 태블릿 5%, 환경 집 78%)임. 세그멘테이션에 민감하며 Silero VAD 기준 `Qwen3-ASR 1.7B`는 카드 8.3% · 블로그 7.4%로 차이가 남.
- 언어 수 표기 차이 : 블로그는 40개 이상, 모델 카드 배지는 45개지만 `config.json`의 `support_languages`에는 한국어 포함 30개만 등재돼 있음.
- 원문에 없음 :
	- 교사 `Rumble-2`의 크기 · 구조 · 점수, 학습 데이터 규모 · 언어별 비율 · 학습 GPU 및 소요 시간.
	- 45개 전체 언어 목록 · 한국어 개별 WER, `Meta omniASR-LLM 7B` · `Whisper large-v3`의 다국어 수치.
	- AppTek 평가의 VAD 설정 · 14개 악센트별 WER, 엣지 기기(CPU · 모바일 · Jetson) 실측 지연과 메모리.

# 정리
- 기존 `Qwen3-ASR` 구조로 Transformers · vLLM 호환을 챙기고, 토크나이저 불일치는 GOLD 온폴리시 증류로 푼 0.5B 오픈 ASR 모델임.
- Apache 2.0 가중치와 언어 자동 감지 · 출력 옵션(`digits` · `filler` · `verbatim`)을 갖춰, 기존 Transformers · vLLM 스택에서 다국어 배치 전사를 돌릴 때 별도 포크 없이 시험해 볼 만함.

# 참고
- [Rumble-2-Flash: an open 0.5B speech model for 40+ languages](https://huggingface.co/blog/rumble-2-flash) — Hugging Face Blog (Reson8)
- [Reson8/Rumble-2-Flash 모델 카드](https://huggingface.co/Reson8/Rumble-2-Flash) — Hugging Face Hub
- [Reson8/Rumble-2-Flash config.json](https://huggingface.co/Reson8/Rumble-2-Flash/raw/main/config.json) — Hugging Face Hub
- [apptek-com/apptek_callcenter_dialogues 데이터셋 카드](https://huggingface.co/datasets/apptek-com/apptek_callcenter_dialogues) — Hugging Face Datasets (AppTek)
