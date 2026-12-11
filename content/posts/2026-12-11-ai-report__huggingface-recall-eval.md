---
weight: 220
title: "Hugging Face recall-eval — 실제 코딩 에이전트 기록으로 메모리 검색 성능을 채점한다"
date: 2026-12-11T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 도구 호출 없는 채팅에선 96%를 찾던 BM25 + 리랭커도 코딩 세션에선 BM25 후보(상위 30개)부터 답의 19% ~ 33%를 놓침 — Hugging Face가 코딩 에이전트 메모리 검색을 채점하려고 공개한 벤치마크임 !

# 개요
- 무엇 : Hugging Face가 2026.12.09 코딩 에이전트 메모리 검색 벤치마크 `huggingface/recall-eval`을 공개함.
- 한 줄 정의 : `recall-eval`은 도구 호출 · 결과가 뒤섞인 실제 코딩 에이전트 세션의 메모리 검색 성능을 채점하는 벤치마크다.
- 원문 : [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval)

# 그래서 도대체 뭔데 ?
- 코딩 에이전트는 세션이 바뀌면 앞선 결정을 잊음. 기존 LongMemEval은 채팅 기록 기반이라 도구 호출 · 결과가 대부분인 코딩 세션과는 구조가 다름.
- Hugging Face가 로컬 메모리 도구 `funes` 개선용으로 3개 언어(영 · 중 · 포르투갈어) · 6세트 · 676문항과 채점기(`score.py`) · 베이스라인(`baseline.py`)을 공개함. 채점은 `found@8` · `MRR` 기준임.
	- 💡 `found@8` : 상위 8개 hit 중 하나라도 정답(`gold`)을 포함하면 찾은 것으로 세는 지표.
	- 💡 `MRR` : 첫 정답 hit 순위 역수(1/순위, 미발견 0)의 전체 문항 평균.

# 어떻게 동작하나 ?
1. 코딩 트레이스 + 채팅 대조군
	- 코딩 4세트(Claude Code · Codex · pi · OpenCode · Cursor · Gemini CLI)와 채팅 대조군 `sharegpt`(영 · 중 동일 2,000세션 · 각 100문항)를 둠.
	→ 같은 검색기가 채팅과 코딩 기록에서 어떻게 갈리는지 드러남.
2. 키워드 누출 방지 질문 · 복수 정답
	- 코딩 4세트는 `decision` · `investigation` · `verdict` 3종(`sharegpt`는 `opening` · `follow-up` · `correction`)이며 답을 빼고 첫 정답과 연속 4단어(중국어 6글자) 이상 겹치지 않게 씀.
	- 예로 `t001`의 `pine-of-glass` · `PR #108`은 정답(341번)에 없고 도구 호출 · 결과 16개 앞에 있음. 요약 · 재진술도 `gold`로 인정함.
3. 4단계 평가와 응답 크기 견제
	- `sessions*.jsonl` 적재 → 원문 1회 질의 → hit별 `(session_id, message)`와 전체 응답 길이(`chars`) 기록 → `score.py`(표준 라이브러리) 채점.
	→ **응답 크기 중앙값(p50 chars)**을 함께 찍어 통째 덤프 편법을 막음.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 (단일 메시지 BM25 + 리랭킹) : `sharegpt`에선 SQLite FTS BM25 상위 30개에 정답 97%가 들어가고 `bge-reranker-v2-m3`로 `found@8` 96%임. 코딩 4세트에선 19% ~ 33%를 놓쳐 23M ~ 600M급 리랭커 5종도 못 살림 (`funes-memory` 54% ~ 58%, 천장 67%).
- 이번 방식 (`funes 1.14.0`) : 청킹 + 벡터 · BM25 하이브리드, 교환 프레이밍, 로컬 리랭커(`gte-reranker-modernbert-base`)와 4개 블록(`text` · `thinking` · `tool_use` · `tool_result`) 균등 배분으로 코딩 4세트 `found@8` 82% ~ 92%를 기록함.
	- 💡 교환 프레이밍 (Exchange framing) : hit 외에 해당 질의응답의 첫 프롬프트 · 다음 프롬프트 직전 어시스턴트 마지막 텍스트 · 다음 프롬프트를 함께 반환.
→ 단일 메시지 검색은 다른 어휘와 도구 로그 뒤 짧은 답변 · 요약을 놓치고 `tool_result` 청크가 대화를 밀어냄. 하이브리드 · 프레이밍 · 블록 분리가 이를 메움.

# 숫자로 보면

베이스라인(BM25 상위 8 / 상위 30 + `bge-reranker-v2-m3`)과 `funes 1.14.0`(30 → 8, 2026.12.04 · 2026.12.10 측정) 비교다.

| 세트 (문항 수) | BM25 단독 (`found@8` / `MRR`) | BM25 + 리랭커 (top-30 천장) | `funes 1.14.0` (p50 chars) | 출처 |
|---|---|---|---|---|
| `funes-memory` (240) | 112 / MRR 0.261 | 140 / MRR 0.391 (161) | 196 / MRR 0.593 (19.4k) | recall-eval, funes-recall-eval |
| `thomasmustier-pi-sessions` (100) | 58 / MRR 0.369 | 74 / MRR 0.491 (77) | 87 / MRR 0.543 (15.7k) | recall-eval, funes-recall-eval |
| `swe-chat-zh` (100) | 67 / MRR 0.299 | 75 / MRR 0.440 (79) | 88 / MRR 0.642 (10.9k) | recall-eval, funes-recall-eval |
| `swe-chat-pt` (36) | 28 / MRR 0.444 | 29 / MRR 0.575 (29) | 33 / MRR 0.660 (16.0k) | recall-eval, funes-recall-eval |
| `sharegpt-en` (100, 대조군) | 94 / MRR 0.513 | 96 / MRR 0.624 (97) | 99 / MRR 0.699 (12.5k) | recall-eval, funes-recall-eval |
| `sharegpt-zh` (100, 대조군) | 85 / MRR 0.403 | 96 / MRR 0.626 (97) | 98 / MRR 0.535 (7.8k) | recall-eval, funes-recall-eval |

`funes 1.14.0` 어블레이션과 리랭커 5종 수치다.

| 비교 항목 | 이전 / 비활성 | 이번 / 활성 | 비고 (출처) |
|---|---|---|---|
| 교환 프레이밍 (코딩 4세트 `found@8`) | hit 메시지만 (`funes-memory` 159 / 240) | 프레이밍 포함 (+15 ~ 30포인트, 196 / 240) | `sharegpt`는 최대 1포인트 (funes-recall-eval) |
| 로컬 리랭커 (`funes-memory` `hit@1`) | 62 / 240 (26%, `no reranker`) | 117 / 240 (49%, `1.14.0`) | 6개 중 5세트 `hit@1` 상승 (funes-recall-eval) |
| 블록 유형 균등 풀 (`funes-memory` `found@8`) | 186 (`no type shares`) | 196 (`1.14.0`) | `pi-sessions` 81 → 87, `swe-chat-zh` 89 → 88 (funes-recall-eval) |
| 오픈 리랭커 5종 6세트 평균 `MRR` (`baseline.py` top-30) | BM25 0.381 | `Qwen3-Reranker-0.6B` 0.528 · `bge-reranker-v2-m3` 0.524 | `funes-memory` 1위 `gte-reranker-modernbert-base` 0.398 (recall-eval) |

- `baseline.py` `--pool 50`(`bge-reranker-v2-m3`)에선 `funes-memory` `found@8`(140 → 148)은 오르나 `thomasmustier-pi-sessions`(74 → 70)는 잡음 증가로 떨어짐.

# 주의할 점 / 한계
- **블라인드 테스트 아님** : `funes` 검증용으로 만든 문항에 `funes`를 튜닝해 홈그라운드 점수임.
- **표본 · 재인덱싱 변동** : 세트당 36 ~ 240문항이고 대응 표본 검정 전이라 몇 문항 차이는 노이즈임. Linux x86_64 CPU · M2 Mac Metal로 나뉘어 돌았고, Mac 재인덱싱(`swe-chat-zh` 86 vs 88)이나 호스트 변경(`funes-memory` Linux 196 vs Mac 200)으로도 흔들림.
- **검색 단독 + 512토큰 절단** : 1회 질의 상위 8개 hit만 보며(재질의 · 생성 제외), `baseline.py` 리랭커는 질문 + 메시지 512토큰까지만 읽음. 3개 언어뿐이고 `sharegpt` 중국어는 기계 번역임.
- **아직 확인 안 된 것** : 타사 메모리 도구 점수, 질의 지연 · 메모리 · 디스크 사용량, 한국어 세션 성능은 원문에 없음.

# 정리
- 채팅 평가에서 가려지던 코딩 세션 검색 실패를 676문항과 응답 크기(`p50 chars`) 동시 채점으로 드러낸 점이 새로움.
- 코딩 에이전트 메모리 도구를 만든다면 `recall-eval` 세션으로 돌려 `score.py`로 채점하고 `baseline.py`와 견줘볼 만함.

# 참고
- [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval) — Hugging Face Blog
- [huggingface/recall-eval](https://huggingface.co/datasets/huggingface/recall-eval) — Hugging Face Datasets
- [dacorvo/funes-recall-eval](https://huggingface.co/datasets/dacorvo/funes-recall-eval) — Hugging Face Datasets
- [huggingface/funes](https://github.com/huggingface/funes) — GitHub
