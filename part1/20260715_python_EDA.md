# python_EDA

## spotify 실제 데이터로 인기곡 특성을 분석해보자.

### 순서
- 1. 데이터 불러오기
- 2. 데이터 전처리
- 3. 탐색적 데이터 분석 (EDA)
- 4. 결론 및 인사이트 도출

- 데이터 명세서 : 데이터셋에 대한 내용을 잘 정리해놓은 문서.

#### 2. 데이터 전처리
- duplicated의 subset 인자로 특정 컬럼만 기준으로 중복 점검

- join함수 : 여러개의 값(대부분 리스트)을 하나의 문자열로 이어붙여줌
	- `lambda x: ', '.join(x)` : 여러 값들을 ,로 하나로 연결해줘!

- str.cat() : 판다스의 str접근자로도 문자열을 합칠 수 있다. (최적화가 되어있어서 데이터가 엄청 많아서 조인이 느리다면 사용)

- 컴프리헨션: 귀찮아서 한줄로 쓰려고 만든 문법, for문, if문을 간편하게 사용



#### 3. EDA

- `select_dtypes()` 로 원하는 타입의 데이터만 확인하기, 보통 include 인자에서 number, object, bool 등으로 데이터 형태에 따라 분석을 진행

- `explode()` : 

- Counter 클래스
	- `from_dict()` 메서드와 orient 인자 
```python
# Counter 객체로 센 값을 DF로 만드는 과정 다양한 방법
# pd.DataFrame([dict(c)]).T
# pd.DataFrame.from_dict(c, orient='index', columns=['count'])
# pd.Series(c, name='count').to_frame()
```


