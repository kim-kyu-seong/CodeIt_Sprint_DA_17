# mission4

## review 및 복습, 틈새개념 정리


### 데이터 전처리
```python
missing_ratio = (health_df.isna().mean() * 100).sort_values(ascending=False)
missing_ratio[missing_ratio > 0]
```

- `mode()`는 series 형태로 가져온다. 최빈값은 범주형에서 쓰이는 대푯값으로, 1개 이상이 될 가능성이 있으므로 원하는 의도대로 쓰려면 인덱싱을 해야한다.

- 수치형 변수의 대체값은 아묻따 중앙값이 안전하다.

- 전처리에서 수치형 변수와 범주형 변수를 미리 리스트형태로 따놔야하는 이유가 많다.

- for문으로 결측 대체하는건 생각 못했었는데 중요할 것 같다.
- 마찬가지로 for문으로 이상치 처리의 반복도 고칠 수 있다.
```python
for col in num_missing_cols:
  if health_df[col].isna().sum() > 0:  # 위의 각 컬럼들의 결측치의 갯수가 0이상이면
      health_df[col] = health_df[col].fillna(health_df[col].median())  # 위의 각 컬럼 하나씩 해당 컬럼의 중앙값으로 결측값 채우기
```

- 처음 이상치를 볼 때 figure-level을 이용해서 여러개의 histplot으로 `kde=True`를 통해서 분포를 찍고 뺄 대상을 고르기.

- 이상치 iqr 관련 찍을때 중간에 상한 하한 기준 `print()`해주는게 좋다.

- 범주형 데이터에 대해서 `map()`을 활용해서 자연어로 변경해주는 것이 좋다.


### EDA

- 대주제가 정해지지 않은 EDA는 모든 변수의 관계성을 확인해서 타겟을 정해야함

- pairplot으로 전체적인 관계성을 볼 때, 데이터가 너무 많은 경우 샘플링을 한다.



- `observed=True`옵션을 통해 존재하는 경우에만 표현하도록 한다.


- 2개의 범주에 대한 빈도 표를 만드는 `pd.crosstab()`, `normalize=index` 옵션으로 비율을 확인하고 시각화 하기 쉽다!

- pandas의 .plot 기능이 막대차트의 `stacked` 인자로 합쳐진 비율 시각화가 용이하다.

	- 난 비율, 레이블 표시가 아직 안익숙해서 어렵다. container객체와 컴프리핸션 공부가 더 필요하겠다. 한번 해놓으면 그냥 가져다 써도 되겠네. 한번 해보자.


- scatter를 그릴때, 데이터 값이 너무 많으면 샘플링을 한다. 왜? 산점도는 경향을 보려고 하는거니까.

- `alpha`인자는 투명도, `s` 점의 크기. 


- 생각보다 한번에 체크할 땐 한번에(axes로 여러개) 그리고 for문 고려하는게 많이 좋다..