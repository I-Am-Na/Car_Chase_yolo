# Project Handoff — Follow-Car YOLO Object Detection

> 다른 컴퓨터/새 대화에서 이어서 작업할 때 에이전트에게 **"HANDOFF.md 읽고 이어서 진행해줘"** 라고 요청하면 됩니다.

---

## 1. 프로젝트 개요
- **목표**: 자율 추종 주행(Follow-Car)용 2-클래스 객체 탐지 모델 학습 및 비교 (`0: RCcar`, `1: dummy`)
- **타깃 카메라 스펙**: `1280 × 720`
- **Google Drive 작업 경로**: `MyDrive/car_chase_yolo/`
  - 데이터셋 zip: `MyDrive/car_chase_yolo/merged_dataset.zip`
  - 가중치 백업: `MyDrive/car_chase_yolo/weights/`
  - 곡선/로그 백업: `MyDrive/car_chase_yolo/plots/`
  - 비교 CSV: `yolo_model_comparison.csv` (v1), `extended_model_comparison.csv` (심층), `yolo_benchmark_v2.csv` (v2 튜닝 실험)

---

## 2. 데이터셋 정리 완료 현황
- 원본 백업 폴더: `RCcar.v1i.yolov8/` (`0: RCcar`, 160장, `1280×720`), `yolo_dataset/` (`0: dummy`, 100장, `640×480`)
- 통합 데이터셋: `merged_dataset/` 및 `merged_dataset.zip` (14 MB)
  - 클래스 ID 충돌 해결: `0: RCcar`, `1: dummy` (`yolo_dataset` 0 → 1 리매핑)
  - 누락 라벨 보완: `yolo_dataset` 100장 전수 확인 후 `RCcar`가 함께 찍힌 3장(`img_0001.txt`, `img_0002.txt`, `img_0003.txt`)에 `0: RCcar` 박스 추가 및 시각 검증 완료
  - 분할: **Train 182장 (184박스) / Val 52장 (53박스) / Test 26장 (26박스)**
  - 참고: `RCcar.v1i.yolov8` 원본 중 일부(train 5, val 5, test 2 — `video1_024`, `video1_047`)는 폴리곤 라벨 형식이며, v2 코드의 `load_gt_boxes()`에서 자동 바운딩 박스 변환 처리 완료.

---

## 3. 완료된 6개 모델 비교 결과 & 최종 모델 선정 (`YOLO26s`)
- **공통 조건**: Colab `Tesla T4`, `Ultralytics 8.4.254`, Ultralytics 기본(Default) 하이퍼파라미터 (`epochs=100, batch=16, imgsz=640, optimizer=auto, lr0=0.01, patience=100, seed=0`)
- **결과 파일**:
  - 통합 CSV: `training complete/all_models_comparison.csv`
  - 비교 그래프: `training complete/model_comparison_charts.png`
  - 심층 평가 완료 노트북: `training complete/evaluate_all_models_extended.ipynb`
  - 학습된 가중치 6종: `training complete/*_default_best.pt`
  - 선정 보고서: `YOLO26s_모델_선정_보고서.md`

| Model | Weight (MB) | Params / GFLOPs | Val mAP50-95 (`RCcar`/`dummy`) | Test mAP50-95 | 실제 Test FP (`conf=0.25`) | Test Avg Conf | Total Latency (FPS) |
| :--- | ---: | :---: | :---: | ---: | :---: | ---: | :---: |
| **yolo26s (최종 선정)** | 19.37 | 9.47M / 20.8 | 0.857 (0.748 / 0.966) | **0.839** | **0건** | 0.8708 | 16.41 ms (60.9 FPS) |
| yolo11s | 18.28 | 9.41M / 21.4 | 0.833 (0.722 / 0.944) | 0.814 | **0건** | **0.8864** | 10.88 ms (91.9 FPS) |
| yolo11n | 5.24 | 2.60M / 6.4 | 0.854 (**0.764** / 0.944) | 0.798 | **0건** | 0.8314 | ~10.9 ms (~92 FPS) |
| yolo26n | 5.19 | 2.39M / 5.4 | 0.843 (0.744 / 0.943) | 0.828 | 12건 | 0.7109 | 12.93 ms (77.4 FPS) |
| yolov8s | 21.47 | 11.13M / 28.4 | 0.845 (0.734 / 0.955) | 0.821 | 10건 | 0.7289 | 8.70 ms (115.0 FPS) |
| yolov8n | 6.20 | 3.13M / 8.6 | 0.858 (0.739 / 0.976) | 0.815 | 8건 | 0.7534 | 8.73 ms (114.5 FPS) |

- **선정 이유**: `Test mAP50-95` 전체 1위(`0.839`), 실제 오탐 `0건`, 높은 확신도(`0.8708`), `60.9 FPS`로 30 FPS 카메라 실시간 제어 여유 충족.

---

## 4. 현재 진행 중인 작업 (Next Step)
- **노트북**: `train_yolo26s_benchmark_v2.ipynb` (Colab에서 4단계 하이퍼파라미터·해상도 튜닝 실험 실행 중)
  - v2 개선사항: ① 폴리곤 라벨 파싱 수정 ② RAM 사전 로드 + 3회 중앙값 속도 측정 ③ `get_flops()`로 GFLOPs 수정 및 영문 컬럼 통일 ④ Core 9 Metrics / Extended Metrics 분리 표시 ⑤ `.svg`/`.png` 곡선 자동 출력 및 Drive 백업
- **실행 중인 4개 실험 (`EXPERIMENTS`)**:
  - 공통 튜닝(`OPTIMAL_TUNED`): `epochs=100, patience=30, cos_lr=True, close_mosaic=20, erasing=0.2, scale=0.6, hsv_v=0.5`
  1. `yolo26s_base_640` (Default baseline)
  2. `yolo26s_tuned_640` (`imgsz=640, batch=16` + `OPTIMAL_TUNED`)
  3. `yolo26s_tuned_960` (`imgsz=960, batch=8` + `OPTIMAL_TUNED`)
  4. `yolo26s_tuned_1280` (`imgsz=1280, batch=8` + `OPTIMAL_TUNED`)

### 이어서 할 일
1. Colab에서 생성된 `MyDrive/car_chase_yolo/yolo_benchmark_v2.csv`와 최적 가중치(`*_best.pt`)를 로컬 `training complete/` 폴더로 가져오기.
2. 4개 실험 결과(`base_640` vs `tuned_640` vs `tuned_960` vs `tuned_1280`) 비교 분석 후 최종 배포 모델 확정 및 `YOLO26s_모델_선정_보고서.md`에 튜닝 결과 섹션 추가.
3. (필요 시) 실제 주행 보드/PC 환경에 맞춰 `FP16 / ONNX / TensorRT` 변환 및 추론 코드 연동.
