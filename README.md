# M2F2-Det Experiments

논문: Rethinking Vision-Language Model in Face Forensics: Multi-Modal Interpretable Forged Face Detector (CVPR 2025 Oral)

- 원본 GitHub: https://github.com/CHELSEA234/M2F2_Det
- HuggingFace: https://huggingface.co/CHELSEA234/llava-v1.5-7b-M2F2-Det

## 실험 규칙

- 에폭, 학습 파라미터 등 고정
- 한 번에 하나씩만 수정 (Ablation Study)
- 추론 코드 수정 우선 → 완료, 학습 코드 수정 진행 중

## 리더보드

| ID | 변경 내용 | Acc | F1 | Precision | Recall | ROUGE_L | CIDEr |
|---|---|---|---|---|---|---|---|
| baseline | HF 저자 공개 가중치, MPS 대응 | 87.50% | 86.57% | 93.55% | 80.56% | 0.6428 | 3.3613 |
| exp_001 | f0 앙상블 | 87.50% | 86.36% | 95.00% | 79.17% | - | - |
| exp_002 | num_beams 1→3 | 82.11% | 80.90% | 90.00% | 73.47% | - | - |
| exp_003 | Dual-round Prompting | 86.81% | 86.13% | 90.77% | 81.94% | - | - |
| exp_004 | Focal Loss (Stage1) | Val AUC 81.19% | - | - | - | - | - |

## 구조

    m2f2-experiments/
    ├── baseline/        # 기준 환경 및 결과
    ├── experiments/     # exp 환경 실험
    └── main_runs/       # 좋은 결과 → main 환경 적용 실행
