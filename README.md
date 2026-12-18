# Artificial Intelligence

> - **주요 실험**: MNIST 손글씨 숫자 분류에서 MLP와 CNN의 정확도와 과적합 정도 비교, Gradio로 직접 그린 숫자를 예측하는 데모 구현 (파이썬프로그래밍 수업 과제, [`DeepLearn_Mnist`](DeepLearn_Mnist))
> - **결과 (10 에폭)**: 테스트 정확도 MLP 97.70%, CNN 98.83%, 학습·테스트 정확도 차이 MLP 1.77%p, CNN 1.13%p
> - **근거**: [`LxNx_Hn_MNIST_MLP_CNN_Analysis.ipynb`](DeepLearn_Mnist/LxNx_Hn_MNIST_MLP_CNN_Analysis.ipynb) 5장 결론과 [`DeepLearn_Mnist/Difference_MLP_CNN`](DeepLearn_Mnist/Difference_MLP_CNN) 학습 화면 캡처

인공지능 수업과 개인 학습에서 구현한 실습을 정리하는 저장소입니다.

## 구성

| 폴더 | 내용 |
|---|---|
| [`DeepLearn_Mnist`](DeepLearn_Mnist) | MNIST 손글씨 숫자 분류. MLP와 CNN을 같은 조건으로 학습해 정확도와 과적합 정도를 비교하고, 전처리(숫자 영역 검출, 여백 추가, 28×28 리사이즈)를 거쳐 직접 그린 숫자를 예측하는 Gradio 데모를 구현 |

## 사용 기술

Python, TensorFlow·Keras, NumPy, Matplotlib, Pillow, Gradio, Google Colab
