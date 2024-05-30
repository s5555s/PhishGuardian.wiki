# 6주차
## AI
### 논문 기반 기능
> URL을 각 부분으로 나눠서 각 부분에 맞는 처리 방법을 통해 전처리를 실시해서 기계학습으로 판별한다.\
> 현재 창을 예시로 할 경우\
> `https://github.com/s5555s/PhishGuardian/wiki/`\
> 위 링크에서 각 부분을 나누면 아래와 같다.\
> 
> github, com, s5555s, PhishGuardian, wiki
> 
> 프로토콜 제외한 URL의 부분을 잡아서 제시한 방식대로 전처리 해서 학습한다.
### html 기반 기능
> python request나 각종 기능 통해서 html을 받고, html내의 태그와 각 내용을 전처리해서 학습한다.
>
### 주요 파일 설명
> [normal 1M.csv](https://github.com/s5555s/PhishGuardian/blob/AI/normal%201M.csv)
>> ![image](https://github.com/s5555s/PhishGuardian/assets/91522318/fb7fb30c-fa28-49fc-bcfd-d748268b045a)\
>> Akamai(https://www.akamai.com/)에서 제공하는 Alexa Traffic Rank를 기준으로 하는 1M개의 도메인과 각 랭크, 확인 날짜가 적힌 파일에서 도메인만을 업로드한 파일이다.\
>> 원본 파일 다운로드 경로 : https://www.akamai.com/ko/security-research/akarank
>
> [abnormal.csv](https://github.com/s5555s/PhishGuardian/blob/AI/abnormal.csv)
>> ![image](https://github.com/s5555s/PhishGuardian/assets/91522318/3a66a719-292a-4627-9a5c-f566b08961a1)\
>> PhishTank에서 제공하는 피싱 URL 목록으로 유효한 기준은 2024년 5월 8일 기준이다.
### URL feature
> ```raw_word_count : 특수 문자 기준으로 나눴을 때 단어의 수
> brand_check_for_domain : 단어 안에 알려진 브랜드인가
> average_word_length : 평균 단어 길이
> longest_word_length : 가장 긴 단어 길이
> shortest_word_length : 가장 짧은 단어 길이
> standard_deviation : 단어 길이의 표준편차
> adjacent_word_count : WDM module 사용시 인접한 단어 수
> average_adjacent_word_lengt : 인접한 단어의 평균 길이
> separated_word_count : 인접한 단어까지 다 분리했을 때 전체 단어 수
> keyword_count : 키워드에 해당하는 단어 수
> brand_name_count : 알려진 브랜드 수
> similar_keyword_count : 키워드와 유사한 단어 수
> similar_brand_name_count : 알려진 브랜드와 유사한 단어 수
> random_word_count : 의미 없는 무작위 단어 수
> target_brand_name_count : 타겟 브랜드 수
> target_keyword_count : 타겟 키워드 수
> other_words_count : 그 어디에도 포함되지 않는 단어 수
> digit_count : 도메인, 서브도메인, 경로 각각의 자릿수
> subdomain_count : 서브 도메인 수
> random_domain : 사전적 단어가 아닌 도메인 여부
> length : 전체 길이
> known_tld : 유명한 TLD를 사용중인가
> www_com : www, com 각각이 존재하는가
> punny_code : punny 코드 사용 여부
> special_character : 특수문자 8종 각각의 수
> consecutive_character_repeat : 같은 철자 반복 등으로 브랜드 이름과 유사한 주소를 사용했는가
> global_rank_check : 웹 사이트가 글로벌 rank 1,000,000 개 안에 들어가는지와 글로벌 rank 각각```
### html feature
> 무의미할 수 있는 태그나 주석에서도 패턴이 있을 수 있다 생각하여 전체 html로 최대 길이를 정해 자르거나 채워서 길이를 맞춰 사용
### Development
> get_data.py : normal 1M.csv를 사용해서 학습에 사용할 데이터(normal_data.csv) 준비하기 위한 프로그램
>> request의 결과물들을 담는다.
>> 형태와 설명은 다음과 같다.
>> 'Domain' : normal 1M.csv에 있는 도메인\
>> 'URL': 도메인 앞에 프로토콜과 서브 도메인을 입력해서 만든 원본URL\
>> 'HTML' : requests.get(이하 request)한 content를 encoding에 맞춰서 decode한 HTML값\
>> 'Headers' : request시 헤더들\
>> 'URL_Destination' : request를 통해 최종적으로 도달하는 URL(redirection 결과)\
>> 'History' : request시 최종 도달하는 URL까지 걸린 횟수(redirection 횟수)\
>> 'Encoding': request시 HTML을 content값으로 encode한 방식\
>> 'Elapsed_Time' : request시 응답을 받은 시간\
>> 'Request' : request시 존재한 요소들(헤더, 쿠키, 등등)
# server
> 사용자 상호작용을 위한 서버 부분
>
### Week2 Development
> figma를 이용하여 PhishGuardian 사이트를 디자인하였다.
> 
> 검색창을 클릭하면 최근 검색 목록이 나온다.
>
> 검색창에 주소를 입력하여 flask에서 서버에 대해 알아보고 있다.
>
> 추후 flask를 이용하여 서버를 구축할 예정이다.
>
### Week3 Development
> 구글 코랩에서 flask 서버를 구동하였다.
> 
> 참고한 사이트는 아래와 같다.
>
> https://velog.io/@e_juhee/python-Flask
>
### Week4 Development
> 중간 과제 발표를 준비하였다.
> 
> 중간 보고서를 준비하였다. 
>
> Figma를 이용하여 웹 페이지를 작성하였다. 
>
### Week5 Development
> Figma를 이용하여 html 페이지 개발하는 방법을 연구하였다. 
> 
> 피그마에서 리액트로 도구를 변경하는 방법을 고려하고 있다. 
>
### Week 6 Development
>> React를 이용하여 Main.js와 Result.js 파일을 생성하였다.\
>> 기존 작업물에 있었던 기능 대부분 구현 완료\
>> 페이지 간 이동 기능 작성중\
>> 이의 신청 폼 기능 작성중\
>> index.js에서 실행 가능하다.
## Conventions
### Commit Conventions
> 기본 commit 메세지 형태를 사용할 것이라
> ```php
> type: subject
> 
> body
> 
> footer
> ```
> 위와 같은 형태로 아래의 type을 사용 예정(필요시 추가 예정)
> ```php
> feat: 새로운 기능 추가
> fix: 수정
> docs: 코드 외 문서 변경
> style: 코드 포맷 변경
> refactor: 코드 구조 변경
> test: 테스트 코드 추가, 수정, 삭제
> revert: 이전 커밋으로 되돌리는 작업
> ```
> subject의 경우 간단한 개조식 구분으로 작성
> 
> body는 가능한 자세하게 작성
> 
> footer는 필요한 경우 추가로 규칙 작성할 예정
### Coding Conventions
> python으로 이루어진 코드는 [PEP 8](https://peps.python.org/pep-0008/)을 기본으로 클래스, 함수, 실행 명령어 순으로 작성한다.
> 
> 그 외 언어를 추가할 경우나 추가 규칙이 필요할 경우 추후 추가할 예정이다.
