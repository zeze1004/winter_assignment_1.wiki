## 과제 1
### 소감:
인공지능 수업에서 음 정규화 음 오버피팅 이정도로만 알고 넘어갔는데, 선형대수 개념으로 접근해 제대로 배울 수 있어 알찬 시간을 가졌다! 

수업 들을 때는 딱히 선형대수 공부의 필요성을 못 느꼈는데

알고나니깐 작은 개념 하나하나가 다 선형대수에서 나온거 같다...선형대수 강의를 들어야할까 고민이 된다😥


### 1. Norm
- Norm은 선형대수에서 벡터의 길이나 크기를 구하는 함수이다.

![](https://user-images.githubusercontent.com/44468282/104123273-9037c400-538d-11eb-9d5c-f2dbc5c36666.png)

p(Norm의 차수)가 1이면 `L1 Norm`,

p가 2면 `L2 Norm`이라 한다. 이 때 n은 벡터의 원소 수이다.

## L1 Norm

![](https://user-images.githubusercontent.com/44468282/104123342-13f1b080-538e-11eb-8da1-32446159f7f0.png)

L1 Norm은 벡터의 각 요소의 절대값의 합이다. 

파이썬에는 L1 Norm 함수를 아래처럼 쓴다.
```python
import numpy as np
np.linalg.norm(np.array, ord=1,axis=1) # ord = 1은 L1 Norm을 뜻한다
```

가령 

## L2 Norm

![](https://user-images.githubusercontent.com/44468282/104123530-130d4e80-538f-11eb-90f8-874f5e4d0108.png)

