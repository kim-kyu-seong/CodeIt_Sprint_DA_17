# 데이터 합치기

## concat()

- 구조가 같은 두 df를 이어붙이기
- axis
- ignore_index

## Join연산(merge)

- pandas에서 join과 merge가 있는데 merge연산을 조언으로 더 잘씀
- on 인자에 키값
- how로 조인 방법 지정 (기본값inner 등)
- suffixes로 동일 컬럼 접미사 설정
- join은 키값이 인덱스로 들어가 있어야만 쓸 수 있음

# 그룹만들기

## groupby'

## Categorical

## 멀티 인덱싱

loc[ ( 튜플 형태로 ) ]

## 통계값 계산(집계)

- agg( )

## 피벗테이블 ( 할 수는 있는데 그룹바이로 대부분 커버 )

```
pd.pivot_table(netflix_df, values='score', index='year', columns='genre')
```

---

# 통계화 시각화

## 박스플랏

- 크게 다를 거 없음.

```
df[['math_score', 'science_score']].plot(kind='box')
plt.show()
```

## 히스토그램

- bins인자 : 그룹의 개수

```
df['height'].plot(kind='hist', bins=7)
plt.show()
```

## 누적값 계산 (cumulative sum, 누적합)

```
df['revenue_cumsum'] = df['revenue'].cumsum()
```

- bar차트로 표현해서 변화율 보면 좋은 지표

```
interest_df['cumulative_multiple'] = interest_df['multiple'].cumprod()
```

- cumprod : cumulative product, 누적 곱셈
  - 복리라던지 누적곱을 시킬때, 소숫점 비율로 표현된 변수의 경우엔 1을 더하는 등, 처리가 필요하다.

# Seaborn

## Seaborn의 주요 패턴

```
sns.set_theme(rc={'figure.figsize': (12, 6)},style='white')
sns.barplot(data=df, x='month', y='total', errorbar=None, hue='workingday') 
plt.show()
```

- `rc`는 runtime configuration, seaborn의 그래프 기본 설정을 지정하는 딕셔너리 형식의 매개변수
- `order` 옵션 : 리스트에 행 값들의 순서를 일일이 지정할 수 있다.
- `hue`는 seaborn에서 색상 구분을 통해 데이터를 그룹화하여 시각화할 때 사용하는 매개변수.
- theme 메서드 : 말 그대로 크기나 스타일 등의 큰 틀의 테마
- 그래프의 종류는 종류명+plot (ex. boxplot, histplot)
- matplotlib과 기본 구조가 동일

```
# 유용한 주요 plot 모음

# stripplot
sns.stripplot(data=df, x='month', y='total', hue='workingday', jitter=True)
# swarmplot
sns.swarmplot(data=df, x='month', y='total', hue='workingday')
# violinplot
sns.violinplot(data=df, x='month', y='total', palette='bright')
# histplot
sns.histplot(data=df, x='registered', bins=10, hue='workingday', multiple='stack', palette='bright')
```

## 상관관계 시각화

```
# 상관관계 단골인 scatter와 회귀선(regression)
sns.scatterplot(data=df, x='temperature', y='total')
sns.regplot(data=df, x='temperature', y='total')
```

- 상관관계 출력

```
df.corr(numeric_only=True)

#  연속형데이터만 남겼을 때 사용가능
numeric_df.corr()['total'].sort_values(ascending=True)


# 히트맵
sns.heatmap(data=df.corr(numeric_only=True))

# 컬럼 하나 지정해서 가져오기 방향성 axis=0
sns.heatmap(data=df.corr(numeric_only=True)[['total']].drop('total', axis=0),  # drop하는 이유는 자기 자신과의 관계 1을 빼고 보여주려고
            annot=True)
```

- 상관관계 등 숫자형 데이터의 통계적 처리가 들어갈 땐 df의 타입을 미리 정제하던지,
- numeric_only=True를 사용하던지.
- annot 옵션 : 히트맵에 레이블 붙여줌
