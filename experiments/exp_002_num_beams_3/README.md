# exp_002: num_beams 1 → 3

## 변경 내용
- cli_DDVQA_det.py: num_beams=1 → num_beams=3

## 결과

| 지표 | 베이스라인 | num_beams=3 | 변화 |
|---|---|---|---|
| Accuracy | 87.50% | 82.11% | ▼ -5.39% |
| F1 | 86.57% | 80.90% | ▼ -5.67% |
| Precision | 93.55% | 90.00% | ▼ -3.55% |
| Recall | 80.56% | 73.47% | ▼ -7.09% |

## 분석
- 모델 출력 텍스트 자체가 망가짐 ("the image", "the image." 등 미완성 문장)
- beam search가 이 모델 구조에서는 오히려 텍스트 생성 방해
- LLaVA 기반 모델은 greedy(num_beams=1)가 더 적합한 것으로 판단

## 결론
num_beams 증가 방향 포기. 다음 실험으로 이동.
