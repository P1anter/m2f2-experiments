# exp_003: Dual-round Prompting

## 변경 내용
- cli_DDVQA_det.py: 동일 이미지에 프롬프트 두 번 추론
- 1라운드: 기본 프롬프트
- 2라운드: "Pay more attention to the face" 추가
- 불일치 시 fake 우선 판단 (Recall 향상 목적)

## 결과

| 지표 | 베이스라인 | exp_003 | 변화 |
|---|---|---|---|
| Accuracy | 87.50% | 86.81% | ▼ -0.69% |
| F1 | 86.57% | 86.13% | ▼ -0.44% |
| Precision | 93.55% | 90.77% | ▼ -2.78% |
| Recall | 80.56% | 81.94% | ▲ +1.38% |

## 분석
- Recall 소폭 향상됐으나 Precision 하락으로 전체 성능 개선 없음
- 불일치 시 fake 우선 전략이 Precision을 희생시킴
- 추론 시간 2배 소요 대비 효과 없음

## 결론
Dual-round Prompting 방향 포기. 학습 코드 수정으로 전환.
