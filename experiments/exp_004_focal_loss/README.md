# exp_004: Focal Loss

## 변경 내용
- stage_1_detection.py: CrossEntropyLoss → FocalLoss(gamma=2.0, alpha=0.25)
- 데이터: FF++ test_only × 5종
- 나머지 파라미터 동일 (epochs=50, batch_size=8, lr=1e-3)

## 결과 (Val AUC 기준)

| | Val AUC |
|---|---|
| baseline (CE Loss) | 81.96% |
| exp_004 (Focal Loss) | 81.19% |
| 변화 | ▼ -0.77% |

## 분석
- Focal Loss가 오히려 성능 하락
- Val AUC 기록이 3번뿐 → valid_step=500 기준으로 학습 데이터가 적어 검증 횟수 부족
- alpha=0.25가 이 데이터셋에 맞지 않을 수 있음

## 결론
Focal Loss 방향 포기. 다음 실험으로 이동.
