## 과제 1
#### 소감:
인공지능 수업에서 음 정규화 음 오버피팅 이정도로만 알고 넘어갔는데, 선형대수 개념으로 접근해 제대로 배울 수 있어 알찬 시간을 가졌다! 

수업 들을 때는 딱히 선형대수 공부의 필요성을 못 느꼈는데

알고나니깐 작은 개념 하나하나가 다 선형대수에서 나온거 같다...선형대수 강의를 들어야하나 고민 된다.😥


## 1. Norm
- Norm은 선형대수에서 벡터의 길이나 크기를 구하는 함수이다.

![](https://user-images.githubusercontent.com/44468282/104123273-9037c400-538d-11eb-9d5c-f2dbc5c36666.png)

p(Norm의 차수)가 1이면 `L1 Norm`,

p가 2면 `L2 Norm`이라 한다. 이 때 n은 벡터의 원소 수이다.

### L1 Norm

![](https://user-images.githubusercontent.com/44468282/104123342-13f1b080-538e-11eb-8da1-32446159f7f0.png)

L1 Norm은 벡터의 각 요소의 절대값의 합이다. 

파이썬에는 L1 Norm 함수를 아래처럼 쓴다.
```python
import numpy as np
np.linalg.norm(array, ord=1,axis=1) # ord = 1은 L1 Norm을 뜻한다
```

가령 `array([1, 1, 1, 1, 1])` 일 때 L1 Norm의 값은 5가 나온다.

```python
array = np.array([1,1,1,1,1])
L1_norm = np.linalg.norm(array, ord = 1)
L1_norm
>> 5.0
```


### L2 Norm

![](https://user-images.githubusercontent.com/44468282/104123530-130d4e80-538f-11eb-90f8-874f5e4d0108.png)

L2 Norm은 각 원소에 제곱을 한 값을 모두 더하고 루트를 씌워준다.

피타고라스 정리는 2차원 좌표 평면상에서 최단 거리를 계산하는 L2 Norm이라 한다.

`array([1, 1, 1, 1, 1])` 일 때 L2 Norm의 값은 2.23xx...가 나온다.

```python
array = np.array([1,1,1,1,1])
L2_norm = np.linalg.norm(array, ord = 2)
L2_norm
>> 2.23606797749979

```

과제에서는 1차원 배열만 매개변수로 받아 `축(axis)`를 따로 설정하지 않았다. 

2차원 배열에서는 다음과 같이 사용할 수 있다.

#### 1) axis = 0
```python
array = np.array([[4,7],[8,5]])
L1_norm = np.linalg.norm(vector, ord = 1,axis = 0) # axis = 0: 열끼리 계산
L1_norm
>> [12. 12.]
```

#### 2) axis = 1
```python
array = np.array([[4,7],[8,5]])
L1_norm = np.linalg.norm(vector, ord = 1,axis = 1) # axis = 1: 행끼리 계산
L1_norm
>> [11. 13.]
```

## 2. singular matrix

singular matrix는 역행렬이 존재하지 않는 행렬을 뜻한다.

역행렬이 없는 singular matrix는 행렬식에서 0을 도출한다.

따라서 행렬식을 구하는 함수인 `np.linalg.det()`의 return 값이 0이면 singular matrix임을 알 수 있다.

#### 예)
```python
array = np.array([[1,2,3],[4,5,6],[7,8,9]])
np.linalg.det(array)
>> 0.0
```

행렬식 계산은 다음과 같다.

![](https://user-images.githubusercontent.com/44468282/104124958-23c1c280-5397-11eb-9456-12ca61926d29.jpg)


#### 참고 사이트

- https://www.youtube.com/watch?v=yoD5tQ1HQRU
- http://taewan.kim/post/norm/
- https://light-tree.tistory.com/125
- https://twlab.tistory.com/43