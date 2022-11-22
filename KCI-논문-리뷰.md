```bash
< 목차 >
Ⅰ. 개괄
Ⅱ. 관련 문헌
Ⅲ. 데이터 및 방법론
Ⅳ. 성능 평가 및 다른 지표와의 비교 
Ⅴ. 결과 및 향후 연구계획 
``` 
#### 데이터 수집기간 : 2005.5월 ~ 2017.12월 (단, 뉴스기사는 2005.1월 ~ 2017.12월)
#### 텍스트 데이터 : 231,699건
- 금통위 의사록 151건 / 뉴스기사 206,223건 / 채권분석보고서 25,325건
![image](https://user-images.githubusercontent.com/109210030/202376175-7de29706-4457-4226-a64f-30ecb8a1ebf2.png)
1) 금통위 의사록 :  Financial Markets, Foreign Currecy 의사록 2,3번째 섹션 대상
2) '금리'를 포함한 연합인포맥스, 연합뉴스, 이데일리 뉴스기사 : header 및 footer 제거된 본문
3) WIEfn 애널리스트 보고서

#### (+) 정형 데이터 : 일별 콜금리, 한국은행 기준금리

#### 진행절차 : 말뭉치 생성 - 텍스트 전처리 - 피처 선택 - 피처들의 극성 분류 - 검증 - 문장과 문서의 감성 측정

1. 수집된 데이터에서 말뭉치 생성

   - topic modeling : Latent Dirichlet Allocation method 

2. 텍스트 전처리 

   - Tokenization  

   - Normalization – removing stopwords – stemming and lemmatization  

   - 한국어형태소 분석 by eKoNLPy – spacing – terminology and foreign words  

3. 피처 선택 

   - 1 to 5 grams 총 73,428 n-grams 

       - n-gram을 형성 시, 명사(NNG), 형용사(VA, VAX), 부사(MAG), 동사(VA) 및 부정어로 품사 태그를 제한
       - 각 문장에서 최적 성능의 n-gram 채택
       - frequency 15회 미만 삭제

4. 피처들의 극성 분류 : 매파적(=금리인상), 온건적(=금리인하), 중립적

  - 궁극적으로 tonet mkt 시장접근법으로 측정한 의사록 어조지수 및 tonet lex 사전접근법으로 측정한 의사록 어조지수 생성

     1) 시장적 접근법 : Naive-Bayes classifier 머신러닝을 이용해 시장정보로부터 극성점수 추출 

         - 4백만개 이상의 문장을 훈련 세트와 테스트 세트로 무작위로 9:1 비율로 분리
         - 해당 말뭉치의 뉴스기사 및 보고서가 발표된 날 기준으로 한달간의 콜 금리 변화가 긍정적(부정적)이면 매파적(온건적)으로 분류
         - 학습된 N그램의 coefficient, 즉 주어진 클래스(매파적/온건적)에 대한 조건부 확률을 산출해 이를 기능의 극성 점수로 사용
         - 극성 점수가 1 초과면 매파적, 1 미만이면 온건적 
         - bagging으로 과정 30번 반복하고 극성 점수의 평균을 최종 점수로 사용함 
         - 최종 lexicon은 18,685 for hawkish and 21,280 for dovish
         - 평균 ACC 86% (positive precision: 90%, positive recall: 84%, negative precision: 82%, negative recall: 88%) 

     2) 어휘적 접근법 : ngram2vec 및 SentProp 이용

         - 231,699개 문서를 ngram2vec 훈련시 파라미터 : 5-grams for center words, 5-grams for context words, window size of 5, negative sampling size of 5, and 300 dimensions for vector representation
         - 말뭉치에는 344,293 개의 유니그램이 있으며 최소 빈도 제한은 25이며, 이는 410,902,512 쌍의 ngram을 산출한 이 결과, n-gram 벡터를 사용하여 hawkish 및 dovish 세트의 동일한 크기의 무작위 하위 집합 10개에 대해 에포크 50회 실행 하여 부트스트랩 적용
         - 임계치는 1.1로 설정하여 그레이존 제거한 최종 lexicon은 11,710 for hawkish and 12,246 for dovish


5. 분류기 및 lexicon 검증

   1) sentiment indicator 성능 검증 

         - 어휘집(lexicon)에 포함되지 않은, 2009년 5월부터 2018년 1월까지의 통화정책 결정에 대한 한국은행 총재의 기자회견에서 나온 소개문 2,341 manually classified sentences – out-of-sample test로 매파적, 중립적 및 온건적으로 분류  


   2) lexicon 정확성 검증 : 매파적, 온건적 문장의 60%를 무작위로 선택하여 NBC를 훈련하고 나머지 문장을 테스트 30회 반복 시 평균 ACC 86% 

         - 시장적접근법 accuracy 68% (positive precision: 63%, positive recall: 75%, positive F1: 68%, negative precision: 74%, negative recall: 62%, negative F1: 67%)

         - 어휘적접근법 accuracy 67% (positive precision: 69%, positive recall: 71%, positive F1: 70%, negative precision: 65%, negative recall: 62%, negative F1: 63%)

6. 감정 평가 : 각 공식 적용

   - Measuring tones of sentences from the features of n-grams  


   - Measuring tones of documents from tones of sentences 

#### 목적 : 

 - 증강 테일러 준칙을 고려할 때 현재와 미래의 통화 정책을 설명하는 도움

 - MPB 거시경제 데이터에서 제외된 추가 정보를 전달하는지 여부를 평가 

https://github.com/entelecheia/eKoNLPy