# serving — 모델 실행 · 비교 · 채점

| 파일 | 역할 |
| --- | --- |
| `run_all.py` | 모델마다 vLLM 서버를 띄워 질문 파일을 일괄 실행하고 끈다. 결과는 한 줄에 한 문항 JSONL(검색 조각, 출력 원문, 시간, 토큰) |
| `평가_실행.sh` | 받기 → 실행 → 채점 → 지우기. 조건 `v2p3` · `v3p3` · `모두` · `점검` |
| `p3_V2.txt`, `p3_V3.txt`, `예시_p3.json` | 지시문 p3(상태 3가지 정의(사전 합의 필요 · 추가 확인 · 공동 처리 불가) + 판정 절차 + 예시 2개) |
| `options_v2.json`, `options_v3.json` | 출력 스키마의 선택지(상태, 판본, 개정 항목, 기준일 종류) |
| `채점.py`, `score_cell.py` | 빠른 요약 채점, 유형별 표 · 혼동표 |
| `convert_retrieval.py`, `make_questions.py`, `make_t2.py`, `make_oracle_page.py`, `make_version.py` | 검색 결과를 실행기 입력으로 변환, 오라클 조건 만들기 |
| `teach.sh`, `make_sft.py`, `train_lora.py`, `merge_lora.py` | 교사 답 생성 → 학습 데이터 → LoRA 학습 → 병합 |
| `prune_layers.py` | 층 제거 초안(검증 전 중단, 근거는 `../docs/설계.md`) |
| `to_submission.py` | 제출 CSV로 펼치기(R3 적용 포함) |
| `모델비교_시각화.py` | 19개 모델 비교 그림 |
| `공개_실행.sh`, `채점_PUB.py`, `봉인_실행.sh`, `채점_봉인.py`, `무규칙_봉인.sh` | 공개 100 · 봉인 50 실행과 채점, 판본 규칙을 끈 분석 실행. 질문 · 정답 파일은 저장소에 없음 |
| [실행표](실행표_1119.md) | 초기 실험 조합 및 입력 파일 기록 |

## 실행 환경과 입력

Linux에서 vLLM으로 실행했다. 실험 당시 버전은 vLLM 0.34.0, PyTorch 2.14, Transformers 5.22다. 모델 폴더는 `/workspace/models/<모델ID>`다. 코드에 등록된 ID와 옵션은 [run_all.py](run_all.py)의 `MODELS`를 참고한다. 학습에는 PEFT가 필요하다.

- `data/`에 평가 문항과 V2 정답, 판본 규칙의 예측이 있다. V3 정답은 [V3 폴더](../data/eval_sets/V3/)에 있다.
- 검색 결과를 만들려면 [검색 모듈](../retrieval/)에서 판본별 규약 PDF를 추출하고 색인을 만든 뒤 `scripts.export_retrieval`을 실행한다. `convert_retrieval.py`로 문항별 검색 결과를 실행기 형식으로 변환한다. 파일명은 [평가 실행 스크립트](평가_실행.sh)에 맞춘다.
- `run_all.ipynb`는 초기 p2 실험용이다. 최종 p3 실험은 `run_all.py`와 `p3_V2.txt` 또는 `p3_V3.txt`를 사용했다.
- 개발 세트 결과는 저장소 루트에서 `python serving/채점.py --replay V3`로 다시 계산할 수 있다. [예측 데이터 설명](../results/)을 참고한다.

`train_lora.py`는 최대 길이 16,384토큰, `warmup_steps`로 고친 최종판이다(8,192에서는 746문항 중 9문항만 남았고, transformers 5.22에서 `warmup_ratio`가 오류).

## 현장 시연 (`현장시연.py`)

질문을 그 자리에서 받아 최종 구성(실시간 검색 + 판정 메모 + 판본 고정 + p3 + R3)으로 판정한다. V2와 V3의 추출 데이터, 모델 가중치 및 vLLM 환경을 먼저 준비한다. 검색·메모·판본은 `../retrieval`의 rag, 지시문·형식·모델 호출은 `run_all.py`를 그대로 쓴다.

```bash
python -m pip install -r ../retrieval/requirements.txt requests
python 현장시연.py --build-index              # 처음 한 번: bge-m3 색인 (CPU 약 1.5분)
 # 현장시연_점검.py는 실험 당시 저장한 검색 결과가 있을 때만 사용한다.
python 현장시연.py --model gemma4-12b-qat      # 질문> 에 문장 입력. :1 :2 :3 시연 질문, :model <ID>, :docs V3, :q
```

- 점검 결과(2026-11-23): V3 문서는 개발 150문항 모두 검색 쪽 · 판본 · 모델 입력 전체가 평가 때와 같다(150/150). V2 문서는 판본 150/150, 모델 입력 67/150이 같다. 개발 150의 V2 실행은 그 전 검색 코드(g2.2 시기)로 만든 파일을 썼고, 현장 시연은 공개 · 봉인 실행과 같은 지금 코드(g3.3)를 쓰기 때문이다.
- 모델 서버는 스크립트가 띄우고 끝나도 켜 둔다. 다른 실험(`run_all.py`)이 돌고 있으면 시작하지 않는다.
