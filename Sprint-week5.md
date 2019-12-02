### 일시
2019/12/2

### 참여자
김준표, 김희라, 우혜주, 육지수

## 🌈 진행자
육지수

## 🌈 이번 주 일정
|날짜 |일정|
|----|---|
|day1|마스터 클래스, 마스터 면담|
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
    - 새로운 파일 생성시 관리 방법
    - 커서 및 스크롤 위치
    - 파일탭에서 파일이 다 닫힌 경우
        - 에디터 visibilty hidden
- CRDT
- Dependency
- 마스터님께 질문할 내용
    - key값


## 🌈 이번주 목표
#### 잘해? 잘해!
- 여러파일 번들링 + Dependency 기능 제공

##### 김준표
- Dependency 해결.then(file loader해결)
- CRDT 프로토타입 만들기

##### 김희라
- Dependency 
- 라이브탭 컨테이너 만들기 

##### 우혜주
- CRDT 프로토타입 만들기

##### 육지수
- project state files key값 id로 바꾸기
- 탐색기 탭 끝장내기
    - 드래그 드랍
    - 파일 삭제
    - 파일 이름 수정
- file loader 보조
