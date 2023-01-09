# GIT 기본
- 작성자 : 이민재
- 생성일자 : 2023.01.09
- history
1. 2023.01.09 : 최초 작성

### 시작
- 생활코딩의 '지옥에서 온 GIT'을 참고함 (https://opentutorials.org/course/2708)
- 오픈소스인 git의 가장 기본적인 활용과 작동 원리를 익힘(init, status, add, commit, log 등)
- 기본적인 리눅스 명령어와 VIM에 대해서도 따라해보기
- 향후 GITHUB와 연계하는 방법까지 확장 예정

'\n'
### GIT 개요
- 버전관리 시스템
- CVS -> SVN -> GIT 순서로 발달
- 본인이 하는 일이 복잡하지 않으면 드롭박스나, 구글 드라이브로 시작하는게 가장 적절함

### GIT 설치 및 실행
- https://git-scm.com/download/win
- 별도 세팅 없이 설치 완료
- window > git bash 실행

### 저장소 만들기
***
- cd [dir] : 디렉토리 이동
- mkdir : 디렉토리 생성
***
- 기본 디렉토리 지정 후 프로젝트 디렉토리 생성 (디렉토리 명 마음대로 하세요)
    > mkdir gitfth
- 프로젝트 디렉토리로 들어갑니다
    > cd gitfth
- 현재 디렉토리를 git의 저장소로 만듭니다.
    > git init

### git이 관리할 대상으로 파일 등록
***
- i : insert
- w : write
- q : quit
***
- 파일 생성
    > vim f1.txt

    > VIM 환경에서 i 입력 (편집모드)

    > 내용 입력 (f1 : 1)

    > esc 눌려 (명령모드)

    > :wq 후 enter
- 프로젝트 폴더 상태 확인
    > git status
- git이 파일을 추적하도록 명령
    > git add
- add 후 프로젝트 폴더 상태 확인
    > git status
- 파일 확인해보자
    > cat f1.txt

### 버전 만들기 (commit)
- 버전을 만든 사람에 대한 정보 설정 (최초 1회 설정 필요)
    > git config --global user.name "자신의 닉네임"

    > git config --global user.email "자신의 이메일"

- commit을 해보자
    > git commit

    > 가장 상단에 1 입력 해보자(i, esc, :wq 사용)

- commit log 확인해보자
    > git log


