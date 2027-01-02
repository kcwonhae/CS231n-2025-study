# Lecture 01. Introduction

Stanford CS231n · Spring 2025  
김채원 | 인공지능공학부 | 2026.12.29

[Course Website](https://cs231n.stanford.edu/2025/) · [Lecture Schedule](https://cs231n.stanford.edu/2025/schedule.html) · [Full Lecture Notes (PDF)](./lecture01.pdf)

---

지난 학기에 인공지능입문을 수강하면서 인공지능의 발전 과정과 퍼셉트론, 역전파, Neocognitron 등을 자세히 공부했었다. 이번 강의에서도 익숙한 내용이 많아 전체적인 흐름을 이해하기 수월했다.

학교에서 배운 내용을 복습하면서 신경망이 컴퓨터 비전 분야에서 어떻게 발전해 왔는지 조금 더 깊이 공부할 수 있었다.

## 1. Human Vision & Computer Vision

Hubel과 Wiesel은 고양이의 시각 피질을 연구하면서 특정 뉴런이 자극의 위치와 방향에 따라 다르게 반응한다는 사실을 발견했다.

- **Orientation Selectivity** — 특정 방향의 선이나 경계에 선택적으로 반응하는 특성
- **Receptive Field** — 특정 뉴런의 반응에 영향을 미치는 시야의 영역

이러한 생물학적 시각 시스템은 이후 CNN의 구조에 영감을 주었다. CNN에서도 초기 계층에서는 선이나 색상과 같은 단순한 특징을 추출하고, 깊은 계층에서는 이를 조합하여 복잡한 패턴을 인식한다.

<p align="center">
  <img src="./images/visual-cortex.webp" width="400" alt="Visual Cortex and CNN Hierarchy">
</p>

<p align="center">
  <em>Figure 1. 생물학적 시각 시스템과 CNN의 계층적 특징 추출 구조</em>
</p>

## 2. Challenges in Computer Vision

카메라는 3차원 공간을 2차원 이미지에 투영한다. 이 과정에서 깊이 정보가 손실되기 때문에 서로 다른 3차원 장면이 동일한 이미지로 나타날 수 있다.

예를 들어 가까이 있는 작은 물체와 멀리 있는 큰 물체가 이미지에서는 같은 크기로 보일 수 있다.

이처럼 관측 결과만으로 원래의 상태를 유일하게 결정할 수 없는 경우는 **Ill-posed Problem**에 해당한다.

David Marr는 시각 정보처리 과정을 다음과 같이 설명했다.

| 단계 | 주요 내용 |
| --- | --- |
| Input Image | 이미지의 밝기 정보 |
| Primal Sketch | 경계선 및 윤곽선 추출 |
| 2½-D Sketch | 관찰자 시점에서 보이는 표면의 깊이와 방향 |
| 3-D Model | 물체 중심의 3차원 구조 표현 |

## 3. Evolution of Deep Learning

| Year | Model / Research | 주요 내용 |
| --- | --- | --- |
| 1957 | Perceptron | 초기 인공신경망 모델 |
| 1980 | Neocognitron | 계층적 특징 추출 |
| 1986 | Backpropagation | 다층 신경망의 학습 방법 발전 |
| 1998 | LeNet-5 | CNN 기반 손글씨 숫자 인식 |
| 2009 | ImageNet | 대규모 이미지 데이터셋 공개 |
| 2012 | AlexNet | 이미지 분류 성능의 획기적인 향상 |

1980년에 발표된 Neocognitron과 2012년의 AlexNet은 국소적인 특징을 추출하고 여러 계층을 거쳐 복잡한 패턴을 인식한다는 공통점이 있다.

<p align="center">
  <img src="./images/neocognitron-alexnet.webp" width="650" alt="Neocognitron and AlexNet Architecture Comparison">
</p>

<p align="center">
  <em>Figure 2. Neocognitron (1980)과 AlexNet (2012)의 구조 비교</em>
</p>

그렇다면 왜 2012년에 이르러서야 딥러닝이 본격적으로 주목받게 되었을까?

| 요소 | 변화 |
| --- | --- |
| Algorithm | 역전파 및 신경망 학습 방법의 발전 |
| Data | ImageNet을 통한 대규모 학습 데이터 확보 |
| Computing Power | GPU를 활용한 병렬 연산 성능 향상 |

이러한 조건이 갖춰지면서 대규모 데이터로 깊은 신경망을 학습하는 것이 가능해졌다.

## 4. Computer Vision Tasks

| Task | 목적 | Output |
| --- | --- | --- |
| Image Classification | 이미지 분류 | Class Label |
| Object Detection | 객체의 종류 및 위치 검출 | Class + Bounding Box |
| Semantic Segmentation | 픽셀 단위 클래스 분류 | Class Mask |
| Instance Segmentation | 개별 객체 단위 영역 구분 | Instance Mask |

Semantic Segmentation과 Instance Segmentation의 차이는 동일한 클래스에 속하는 객체를 개별적으로 구분하는지에 있다.

예를 들어 이미지에 세 명의 사람이 존재한다면 Semantic Segmentation에서는 세 사람에 해당하는 픽셀이 모두 동일한 클래스로 분류되지만, Instance Segmentation에서는 각각의 사람에게 서로 다른 마스크가 할당된다.

---

## Additional Study

### 데이터가 많아지면 모델의 성능은 항상 좋아질까?

이번 강의에서 가장 흥미로웠던 부분은 Neocognitron과 AlexNet의 구조를 비교한 내용이었다.

인공지능입문 수업에서는 Neocognitron이 필기체 숫자를 인식하는 과정과 신경망의 구조를 중심으로 공부했었다. 이번 강의에서는 비슷한 구조가 이미 존재했음에도 두 모델 사이에 32년의 간격이 있었다는 점이 인상 깊었다.

특히 ImageNet의 등장으로 대규모 데이터를 확보할 수 있게 되었다는 내용을 들으면서 데이터의 양과 다양성에 대해 생각해 보았다.

학부연구생으로 초음파 신호 데이터를 분석할 때도 측정 조건에 따른 데이터 분포의 차이가 분류 성능에 영향을 미칠 가능성을 고민한 적이 있다.

이미지 데이터에서도 비슷한 환경에서 촬영한 이미지 10,000장과 다양한 환경에서 촬영한 이미지 5,000장 중 어떤 데이터로 학습한 모델이 새로운 환경에서 더 좋은 성능을 보일지 궁금해졌다.

이후 이미지 분류 모델을 직접 구현하면서 다음 내용을 확인해 보고 싶다.

- 학습 데이터의 양에 따른 정확도 변화
- 데이터의 다양성이 일반화 성능에 미치는 영향
- Data Augmentation을 적용하기 전후의 성능 비교

---

## References

- [Stanford CS231n Spring 2025](https://cs231n.stanford.edu/2025/schedule.html)
- 숙명여자대학교 인공지능입문 강의자료
  - 3장. 인공지능 연구와 구현
  - 7장. 신경망 개념과 응용
  - 8장. 머신러닝의 학습과 분류
