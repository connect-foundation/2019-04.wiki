### 일시
2019/12/2

### 참여자
김준표, 김희라, 우혜주, 육지수

## 🌈 진행자
육지수d

## 🌈 이번 주 일정
|날짜 |일정|
|----|---|
|day1|마스터 면담|
|day2||
|day3|마스터 클래스|
|day4||
|day5|버그데이 & 기술공유|

## 🌈 논의할 사항
- Project context에 대한 심도 있는 이야기
    - openFileList를 어디서 관리할지
        - file tab에서 관리하자!
    - key값을 뭘로 하는 것이 좋을까
        - 현재는 key값이 path
            - 파일이 리네임되는 상황에서 좋지 않은 방법이다
        - uuid vs objectId
            - objectId
    - 새로운 파일 생성시 관리 방법
        - 임시키값의 이야기였나요.
        - 새로운 파일 생성 시 서버에 요청을 보낸다!
    - 커서 및 스크롤 위치
        - monaco 내부의 무엇을 사용
    - 파일탭에서 파일이 다 닫힌 경우
        - 에디터 visibilty hidden
- CRDT
    - 가용성 vs 신뢰성
    - 언제든 입력 vs 정확하게 입력하는 거 보장
    - plan B
        - 전에 준표님이 하셨던 `firepad`
            - firebase안에 있는 realtime db를 이용한 라이브러리  
- Dependency
    - npm search 방식

- 마스터님께 질문할 내용


## 🌈 이번주 목표
#### 잘해? 잘해!
- 여러파일 번들링 + Dependency 기능 제공

##### 김준표
- Dependency 해결.then(file loader해결)
- CRDT 프로토타입 만들기

##### 김희라
- 라이브탭 컨테이너 얼굴 만들기
- Dependency

##### 우혜주
- 디펜던시 탭 state 관리
- CRDT 프로토타입 만들기

##### 육지수
- project state files key값 id로 바꾸기
- 탐색기 탭 끝장내기
    - 드래그 드랍
    - 파일 삭제
    - 파일 이름 수정
- file loader 보조

