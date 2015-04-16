# Sprint 1
## 생각 1
Outcome (Y): 정답(1), 무응답(0), 오류(-1)

X

- 각 단어별 정보가; 예, 고유명사 - high information (e.g., .3), 년도 - 중간 information (e.g., .1)
- 각 유저별 response threshold of accumulated information (예, user 1은 .8만큼 accumulation되었을 때 buzz, user 2는 1.2만큼 accumulation되었을 때 buzz)
- 문제별 난이도: 평균 응답 length (예, 문제 1(고난이도)은 답하는데 1.2만큼 정보가 필요, 문제 2(저난이도)는 답하는데 0.7만큼 정보 필요)
- 토픽별 난이도: 평균 응답 length 

### Task 1: Question Parsing 
by Sanghee Kim
- 연도 파싱하기 (예, 1998 -> YYYY, 987 -> YYYY)
- 이름 파싱하기 (예, Albert Einstein -> NAME)
- 지명 파싱하기 (예, Hudson River -> LOCA)
- 직업 파싱 (예, painter -> JOB)
- 인용 파싱 (예, "xxx" -> QUOTE)

### Task 1-1: 
R_square -> RMSE (Hui Soon Kim)

### Task 2: 단어 정보가 모델 (word weights)

### Task 3: user, question, topic 정보
    Choong-Wan will think about these