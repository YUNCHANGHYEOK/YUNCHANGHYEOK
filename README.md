# 윤창혁 · Changhyeok Yun

**Computer Vision · Embedded Systems**<br>
인천대학교 임베디드시스템공학과 학부생 · 2021.03 – 현재

적은 수의 예시로 이미지에서 물체의 윤곽을 찾는 방법을 연구합니다. 카메라에서 얻은 정보를 로봇의 주행과 RC카의 조향에 활용하는 시스템도 만듭니다.

[Vision AI 교재](https://github.com/YUNCHANGHYEOK/vision-ai-notes) · [이메일](mailto:ytprimegoon@gmail.com)

## Research · 연구

![Few-shot Segmentation 연구 결과. 데이터셋 6개와 시드 3개에서 평균 mIoU가 59.10%에서 60.04%로 0.94%p 개선됐습니다. 오른쪽은 마스크 개념도입니다.](assets/research.svg)

**프롬프트 최적화 기반 Few-Shot Segmentation 성능 개선**<br>
2026.06 – 2026.10 · [KIIS 2026 추계학술대회](https://kiis.or.kr/conference/conference01_1.asp?AC=0)

여러 후보 중 물체의 윤곽을 가장 잘 잡아낸 마스크를 어떻게 고를 수 있을까요? PR-MaGIC을 재현한 뒤 RMS 기반으로 특징을 갱신하고, 전경과 배경 점수를 함께 고려해 마스크를 선택했습니다. 데이터셋 6개와 시드 3개에서 평균 mIoU가 **59.10%에서 60.04%로 0.94%p** 높아졌습니다.

## Selected Projects · 주요 프로젝트

**[OMZ · 지하주차장 자율순찰 로봇](https://github.com/OMZcapstone/omz_ws)**<br>
캡스톤 디자인 · 2025.09 – 2026.09

ROS 2와 Nav2로 지하주차장을 자율 순찰하는 로봇을 개발했습니다. 차량과 보행자를 감지하고 번호판을 인식해 불법 주차 여부를 확인합니다.

**[ESW Contest · 멀티모달 사람 감지](https://github.com/ESW-contest/ESW-Contest)**<br>
임베디드 소프트웨어 경진대회 · 2025.08 – 2025.09

Raspberry Pi에서 RGB 카메라, 열화상 카메라, 마이크의 입력을 결합해 사람이 있는 위치와 방향을 추정했습니다.

**WebRTC 기반 라인트레이싱 RC카**<br>
팀 프로젝트 · 2025.06

시스템 설계와 통합을 맡았습니다. PiCamera2 영상에서 주행선을 찾고 Arduino의 PWM 신호로 조향을 제어하는 알고리즘을 최적화했습니다.

## Learning Resources · 공개 학습 자료

**[그림으로 읽는 Vision AI](https://github.com/YUNCHANGHYEOK/vision-ai-notes)**

픽셀 하나의 RGB 값에서 시작해 CNN과 Vision Transformer의 구조를 살펴보고, 논문의 수식과 성능표를 해석하는 12주 한국어 교재입니다.

[첫 강의 읽기](https://github.com/YUNCHANGHYEOK/vision-ai-notes/blob/main/01_Image_and_Tensor/README.md) · [12주 개념 지도](https://github.com/YUNCHANGHYEOK/vision-ai-notes/blob/main/00_Roadmap/README.md)

## Tools · 사용 기술

- **Computer Vision**　Python · PyTorch · OpenCV
- **Embedded & Robotics**　C · Raspberry Pi · Arduino · ROS 2 · Nav2
- **Development**　Git · GitHub
