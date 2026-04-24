# Baseline

## 환경

| 항목 | 내용 |
|---|---|
| 기기 | MacBook Pro 14, Apple M5 Pro |
| 메모리 | 48GB |
| OS | macOS Tahoe 26.4.1 |
| GPU | Apple MPS (CUDA 없음) |
| conda | m2f2det (Python 3.10) |

## 모델

| 항목 | 내용 |
|---|---|
| 가중치 | HuggingFace 저자 공개 (llava-v1.5-7b-M2F2-Det) |
| 모델 구조 | CLIP + EfficientNet-B4 + Vicuna-7b (LLaVA 기반) |
| Stage-1 가중치 | current_model_180.pth (저자 공개, 1.99GB) |

## 추론 데이터

| 항목 | 내용 |
|---|---|
| 이미지 | DDVQA c40 test (144장) |
| QA쌍 | utils/DDVQA_eval/c40/test.jsonl (1,070개) |

## MPS 수정사항

- cli_DDVQA_det.py: device mps, cuda() → to(device)
- cli_DDVQA_exp.py: device mps, cuda() → to(device), append → 덮어쓰기
- builder.py: MPS device_map, low_cpu_mem_usage 수정
- llava_llama.py: torch.load map_location="cpu", weights_only=False
- model.py: flash_attn MHA → PyTorch MHA 대체

## 결과

| 지표 | 값 |
|---|---|
| Accuracy | 90.97% |
| F1 | 90.44% |
| Precision | 96.09% |
| Recall | 85.42% |
| ROUGE_L | 0.6428 |
| CIDEr | 3.3613 |
