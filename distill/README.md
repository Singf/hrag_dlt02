# distill — 증류 데이터

| 파일 | 내용 |
| --- | --- |
| `질문생성/b01.py` ~ `b09_contrast.py` | 학습 질문 860개 생성(유형별 묶음 8개 + 판정만 갈리는 대조 문항 60) |
| `overlap_check.py` | 학습 질문이 평가 세트와 겹치는지 검사(문장 유사도 + 겹친 숫자) |
| `겹침검사_결과.csv`, `겹침검사_결과_S0801-S0860.csv` | 학습 문항별 가장 비슷한 평가 문항 번호와 유사도. 평가 문항 원문은 지움 |
| `C가_고른_문항_V2.txt`, `C가_고른_문항_V3.txt` | 교사(gemma4-31b) 답을 정답과 대조해 통과한 문항 번호. V3 746개로 학습 |

[학습 질문](../data/distill_questions/)과 [교사 모델의 판정](../results/predictions/results_TEACHp3_860_V3.jsonl)을 함께 확인할 수 있다. LoRA 학습에는 원래의 교사 답변과 검색 문맥이 추가로 필요하다. [학습 데이터 구성](../serving/make_sft.py) · [학습](../serving/train_lora.py) · [병합](../serving/merge_lora.py)
