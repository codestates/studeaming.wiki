# TEAM Semicolon

### :art: FRONT-END

<details>
<summary>문예인</summary>
<br />

**Role & Position**   
`Team leader` `Front-end`

**Stack**  
`Javascript` `react` `redux` `styled-component` `day.js` `greensock` `axios` `redux-persist` `AWS`
<details> 
<summary><b>Works</b></summary>
<br />

**1. Auth**
  - 회원가입 구현 및 개인정보 수집 및 이용 동의 약관 제작
  - 자체 / 소셜 로그인 구현
  - 비밀번호 변경 및 회원 탈퇴 구현
  - redux-persist를 이용한 데이터 로컬 저장

**2. Mypage**
  - 회원 정보 열람 모달 구현
  - 달력 구현
    - 공부 시간에 따라 월별 시각화
    - 매일 공부 기록 열람 및 코멘트 작성 모달 구현

**3. Streaming **
  - 스트리밍 세팅창 구현       
  - ASMR 미리들어보기 기능  구현

**4. Landing**
  - 스크롤 애니메이션 구현

**5. Components & Etc** 
  - 팔로우 버튼 및 일반 재사용 버튼 구현
  - Footer
  - Global Styling
  - 로고 제작

**6. 공동 작업**
  - Prototype 구현
  - 페이지 디자인 및 CSS 검토 
   - 클라이언트 배포 자동화

</details>

--- 

</details>

</details>

<details>
<summary>황교식</summary>
<br />

**Role & Position**   
`Team member` `Front-end`

#### Stack
`JavaScript` `React` `Redux` `axios` `styled-components` `redux-persist` `greensock`

<details> 
<summary><b>Works</b></summary>
<br />

**1. Landing**
  - DrawSVG Welcome Intro
  - Background Wiggle animation

**2. Home**
  - Slide 구현 
    - 이미지 넘기기, 자동 넘기기
  - 스트리밍 목록 grid 디자인
  - 스트리밍 목록 검색, 필터 기능

**3. SideLog**
  - Toggle
    - 토글 생성, 삭제 기능
    - 토글 켤 때 로그 기록 시작하는 기능
  - LogChart
    - 토글 켠 시간만큼 로그 채워지는 기능
  - UserInfoEdit
    - 프로필 사진, 닉네임, about 변경

**4. Viewer**
  - audio 음소거 기능
  - full screen 기능

**5. Studeamer** 
  - 방 제목 변경, 방송 종료 기능

**6. Chat**
  - 채팅 자동완성 및 보내기 기능

**7. 공동 작업**
  - 프로토타입 구현
  - 클라이언트 배포
  - 랜딩 페이지 디자인 및 각 컴포넌트 디자인 수정

</details> 

---

</details>


### :gear: BACK-END

<details>
<summary>안민수</summary>  
<br />

#### Role & Position
`Team member` `Back-end`

#### Stack
`Node.js` `Express` `socket.io` `socket.io-client` `WebRTC` `AWS`

<details> 
<summary><b>Works</b></summary>
<br />

**1. Streamer 페이지**
 - 방송을 시작할수 있는 라이브 스트리밍 기능 구현
 - 시작전에 입력한 방 제목을 방송도중 변경할수있는 기능 구현
 -  정해진 메세지를 채팅창에 전송할수 있는 실시간 채팅 기능 구현

**2. Viewer 페이지**
 - Streamer가 시작한 방송에 접속할수 있는 기능 구현
 - 정해진 메세지를 채팅창에 전송할수 있는 실시간 채팅 기능 구현
 
**3. AsmrSound 페이지**
 - 저장된 ASMR 사운드를 무한 재생 시켜놓은 페이지 접속할수있는 기능 구현
 - 정해진 메세지를 채팅창에 전송할수 있는 실시간 채팅 기능 구현

**4. Server socket**
 - 클라이언트에서 보내온 socket 정보를 받아 처리하고 필요한 정보를 보내주는 기능 구현

**5. 공동 작업**
 - 서버 배포

</details>

---
 
</details>

<details>
<summary>나수민</summary> 
<br />

**Role & Position**   
`Team member` `Back-end`

**Stack**
`Node.js` `Express` `nodemailer` `mySQL` `sequelize` `bcrypt` `socket.io` `multer` `AWS`

<details> 
<summary><b>Works</b></summary>
<br />

**1. Setting**
  - 데이터베이스 모델 작성
  - API 문서 작성
  - 서버 구축

**2. 회원 기능**
  - 사이트 자체 회원가입(이메일 인증) 기능 구현
  - 로그인 / 로그아웃 / 회원정보 수정 / 회원탈퇴 기능 구현
  - Google, Kakao 소셜로그인 구현
  - multer를 이용해 서버에 프로필 이미지 저장

**2. 유저 프로필 조회 / 팔로우**
  - profile API
    - 타 유저 정보 조회
  - follow API
    - 타 유저 팔로우 / 팔로잉 목록 조회

**3. 공부 기록**
  - studytoggle API
    - 공부 시간을 측정할 수 있는 과목별 토글 등록, 조회, 수정
  - studylog API
    - 과목별 토글 on/off를 통한 스터디로그 등록
    - 클라이언트 타임존을 고려한 일자별 공부시간, 로그 조회
  - comment API
    - 일자별 comment 등록, 조회, 수정
  - report API
    - 한 달간 일자별 공부 시간 조회 / 총 공부 시간, 스터디밍 시간 조회

**4. 뱃지 기능**
  - achievement API
    - 사용자 업적 뱃지 목록 조회
  - 각 업적 관련 작업을 수행할 때마다 달성 조건을 확인하고 업데이트
  - cronjob을 이용해 매주 월요일 달성 조건을 확인하고 업데이트 자동화

**5. studeaming(study streaming) 기능** 
  -  studyroom API
    - 스트리밍하는 스터디룸 등록, 조회
  - 유저별 방송 시간, 시청 시간 저장
  - 서버-클라이언트
    - Websocket과 RTCPeerConnection을 이용해 스트리머-시청자 간 비디오 통신 활성화, 다른 시청자 정보 받아오기

**6. 공동 작업**
  - 데이터베이스 schema 디자인
  - aws 도메인 등록과 인증서 발급으로 https 서버 배포


</details>