
<details>
<summary>19/11/11</summary>
  
  [스프린트 회의 바로가기](https://github.com/connect-foundation/2019-04/wiki/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-week1)
  
</details>
<details>
<summary>19/11/12</summary>
  

#### 일시
2019/11/12

#### 참여자
김준표, 김희라, 우혜주, 육지수

## 🌈 아침 담소
#### 김준표
- 유튜브를 시청했다.
- 어떤 남자가 정글에서 사는 다큐같은 영상이였는데 너무 재밌었다~
- 그러다 정신차리니 1시반...
- 건물주 하고 싶다...

#### 김희라
- 너무 푹 주무셨다~ 못일어나실뻔..
- 희라님은 공릉에서 3년 사셨다고 했다.

#### 우혜주
- 남자친구를 보고 밥먹고 집가서 핸드폰을 하고 시계를 보니 1시반 한숨 30분 쉬고 2시에 주무셨다고 한다.
- 눈을 떴는데 주말인 줄 알았다고 한다.
- 집주인에게 계약연장할거냐는 전화가 왔다.이사가고 싶은데 시기가 너무 애매하다. 

#### 육지수
- 11시에 퇴근해서 엄마랑 통화하고 집가서 밀린 빨래 뽝 했어요. 3시까지 좀 개발하다가 잤어요. 요새 잠이 안와요. 3시에 잤다가 8시에 일어나서 오늘 1등으로 오셨어요.

#### 그외 잡담
- 공릉이 살기 좋다

## 🌈 어제 한 일
#### 김준표
- webpack dev server 기초만듦

#### 김희라
-  팀 규칙 문서화

#### 우혜주
- CodeSandbox 블로그에 적혀있는 서비스를 만들게 된 계기, 만들어가는 초기 과정, CodeSandbox v1.5 등에 관한 글 번역

#### 육지수
- docker를 이용한 개발환경 구축 prototype(reverse proxy + client server + api server + db server)
- travis를 이용한 CI flow 파악(build - test - deploy)


## 🌈 오늘 할 일
#### 김준표
- webpack dev server의 컴파일 속도 튜닝
- esLint, prettier, husky 적용
- webpack dev server 완성이 목표입니다.

#### 김희라
- 팀 규칙 문서화
- 노션 문서 깃헙 위키 이주 
- express boiler plate

#### 우혜주
- CodeSandbox 블로그의 나머지 기술 공유 글 번역
- cutsom react & webpack boiler plate

#### 육지수
- travis CI와 docker hub에 docker image 배포를 통한 CI/CD flow prototyping
- docker와 travis에 대한 기술 공유 글 작성하기

## 🌈 우리 팀 일정
```
10:00~10:15 스크럼
12:00~13:00 점심 
14:00~15:00 팀 회의
18:40~19:00 오늘의 회고
``` 



- 팀 회의
    - 팀 규칙 2차 
- 이슈
   - material-ui의 grid를 사용하자.
  
  
</details>
<details>
<summary>19/11/13</summary>
191113 데일리 스크럼

### 일시

2019/11/13

### 참여자

김준표, 김희라, 우혜주, 육지수

## 🌈 아침 담소

#### 김준표
네이버 계열사의 회사들은 콜라 300원 자판기가 있다. - 개꿀

#### 김희라
아침에 오는데 그.. 승빈님 옆에서 그냥 핸드폰하는데 바로 옆에 서 계셨다. 그리고 나서 갈아타는데 종화님도 만났다.

#### 우혜주
약속을 잘 다녀오셨다. 신나서 사진을 많이 찍으셨다. 강남에서 밥을 먹으러갔는데 사람이 많아서 근처에 퓨전치킨? 집을갔는데 입맛에 너무 안맞아가지고 조금만 먹고 나와서 카페를갔는데 지하1층에 아무도 없어서 신나게 사진을 찍었다.
이사를 가려고요. 장소는 미정이고, 이사갈 거예요! 

#### 육지수
지수님은 11시 퇴근하고 2등으로 출근하셨다고 한다.
아는형이 웍스 모바일에 다니는데 올해 동계 채용형 인턴십을 진행한다고 한다.
다들한번 써보자 :)

## 🌈 어제 한 일

#### 김준표
- react dev server, eslint, prettier 설정
- 트랜스 파일링 공부

#### 김희라
- NoSql DB design 공부
- 문서 템플릿 작성

#### 우혜주
- 코드 샌드박스 블로그 정리

#### 육지수
- travis CI 프로토타이핑
- travis로 docker hub에 image push 프로토타이핑
- 프로젝트 기본 개발환경 구성

## 🌈 오늘 할 일

#### 김준표
- 개발환경 세팅 및 개발 시작
- webpack과 babel의 구현 방법 확인 및 트랜스파일링하여 웹위에서 동작 가능한지 리서치
- CDN을 스크립트에서 불러오고, 단일파일을 동적으로 번들링하여 화면에 랜더링할 수 있는지 확인

#### 김희라
- DB 초기 모델링
- 개발환경 세팅

#### 우혜주
- 이력서 작성하기
- API 설계 문서 작서
- 프로젝트 기본 개발환경 세팅

#### 육지수
- 이력서 작성하기
- branch 전략 그림으로 그리기
- 실제 물리서버에서 docker container 실행 하고 정상 작동 확인하기(Nginx + client + api server + db)
- Travis를 이용한 CD(Continuous Delivery & Deploy) 설정 프로젝트에 적용


## 🌈 우리 팀 일정

```
    10:00~10:30 스크럼
    11:00~12:00 마스터 클래스 - 테스트 코드와 TDD
    12:00~13:00 점심 
    13:00~14:00 팀 회의
    18:40~19:00 오늘의 회고
```

[오늘의 회의 이슈 바로가기](https://github.com/connect-foundation/2019-04/issues/56) 
  
  
  
</details>
<details>
<summary>19/11/14</summary>
  
  
  
  
</details>
<details>
<summary>19/11/15</summary>
  
  
  
  
</details>