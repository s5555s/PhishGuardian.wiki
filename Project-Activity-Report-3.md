# 3주차
## AI
### 논문 기반 기능
> URL을 각 부분으로 나눠서 각 부분에 맞는 처리 방법을 통해 전처리를 실시해서 기계학습으로 판별한다. 
> 
> 현재 창을 예시로 할 경우
> 
> `https://github.com/s5555s/PhishGuardian/wiki/`
> 
> 위 링크에서 각 부분을 나누면 아래와 같다.
> 
> github, com, s5555s, PhishGuardian, wiki
> 
> 프로토콜 제외한 URL의 부분을 잡아서 제시한 방식대로 전처리 해서 학습한다.
### html 기반 기능
> python request나 각종 기능 통해서 html을 받고, html내의 태그와 각 내용을 전처리해서 학습한다.
# server
> 사용자 상호작용을 위한 서버 부분
>
>### Week2 Development
> figma를 이용하여 PhishGuardian 사이트를 디자인하였다.
> 
> 검색창을 클릭하면 최근 검색 목록이 나온다.
>
> 검색창에 주소를 입력하여 flask에서 서버에 대해 알아보고 있다.
>
> 추후 flask를 이용하여 서버를 구축할 예정이다.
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

