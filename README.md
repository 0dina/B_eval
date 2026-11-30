# Traffic Sign Evaluation Dataset B

교통 표지판 탐지 평가용 이미지와 YOLO 형식 라벨을 모아 둔 저장소입니다. 학습·추론 프로그램은 포함하지 않습니다.

## 구성

- [images/](images/): 평가 이미지
- [labels/](labels/): 이미지에 대응하는 YOLO 라벨
- [data_B.yaml](data_B.yaml): 데이터 경로와 클래스 정의

클래스는 `30km_limit`, `50km_limit`, `crosswalk`, `kidprotectzone`, `noparking`, `stop`, `oneway`, `slow`의 8종입니다.

## 사용 전 확인

`data_B.yaml`의 `path`는 작성자의 Windows 절대 경로입니다. 내려받은 저장소의 실제 절대 경로로 수정한 뒤 사용하세요.

현재 설정의 `train`, `val`, `test`는 모두 같은 `images` 폴더를 가리킵니다. 이는 분리된 학습·검증·테스트 세트가 아닙니다. 평가용 데이터로 사용한다면 학습 데이터와의 분리를 별도로 유지해야 합니다.

관련 실험 설명과 결과 그림은 [Integrated-Traffic-Sign-Detection](https://github.com/0dina/Integrated-Traffic-Sign-Detection)에 있습니다. 데이터 사용 조건은 원래 취득 출처에서 확인하세요.
