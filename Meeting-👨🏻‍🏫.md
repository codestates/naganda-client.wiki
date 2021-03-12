### 1주차 | 2월 17일 - 2월 23일
<details>
<summary>0️⃣1️⃣ 02월 17일(Wed) - 팀명 결정 및 포지션 선정</summary>
<h2>2월 17일 회의기록</h2>
<ul>
  <li> <b>회의 내용</b>
    <ul>
      <li><b>팀 이름 선정</b> : Zoom In Center (주민센터)</li>
      <li><b>팀장 선정</b> : 박단비 님</li>
      <li>프로젝트 주제선정에 대한 논의 (아직미정)</li>
      <li><b>포지션 결정</b>
        <ul>
          <li>Frontend : 이정환님, 정광묵님</li>
          <li>Backend : 박단비님, 박수현님</li>
        </ul>
      </li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li>Eslint 사용에 필요한 옵션에 대하여 2-3가지 정도 생각해 오기</li>
      <li>프로젝트 주제관련 아이디어에 대해 생각해 올 것</li>
      <li>깃허브 Repository 포크 진행 (클론은 프로젝트 주제가 정해진 뒤에 진행할 예정)</li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>0️⃣2️⃣ 02월 18일(Thu) - 프로젝트 주제 선정</summary>
<h2>2월 18일 회의기록</h2>
<ul>
  <li> <b>회의 내용</b>
    <ul>
      <li><b>프로젝트 주제선정</b> : 국내여행을 기준으로 하루여행을 계획하는 웹</li>
      <li><b>프로젝트 이름선정</b> : 나간다(나도간다)</li>
      <li>Bare minimum, Advanced, Nightmare별 기능설계</li>
      <li>Wire Prame 작성 (미완성)</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li>웹 로고 구상해오기</li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>0️⃣3️⃣ 02월 19일(Fri) - 플로우차트 스케치 및 API 작성</summary>
<h2>2월 19일 회의기록</h2>
<ul>
  <li> <b>회의 내용</b>
    <ul>
      <li>프로젝트 로고 확정</li>
      <li>플로우 차트 작성 완료</li>
      <li>스키마 가확정</li>
      <li>Gitbook API 작성</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li>Node Version : v14.15.5 로 통일</li>
      <li>프론트, 백엔드 에서 사용할 기술스택 체크할 것</li>
      <li>차주 API 작성 확정 후 움직이는 플로우차트 작성</li>
      <li>Commit convention 은 재논의 예정, Eslint 도 구체적인 예시 확인예정</li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>0️⃣4️⃣ 02월 20일(Sat) - 각 파트별 스택 학습</summary>
<h2>2월 20일 기록</h2>
<ul>
  <li>프론트앤드 : 디자인에 대한 상의 후 학습</li>
  <li>백엔드 : API작성 및 mongoDB 학습</li>
</ul>
</details>

<details>
<summary>0️⃣5️⃣ 02월 21일(Sun) - 각 파트별 스택 학습</summary>
<h2>2월 21일 기록</h2>
<ul>
  <li>프론트앤드 : 디자인에 대한 상의 후 학습</li>
  <li>백엔드 : API작성 및 mongoDB 학습</li>
</ul>
</details>

<details>
<summary>0️⃣6️⃣ 02월 22일(Mon) - API 검토 및 팀룰 결정</summary>
<h2>2월 22일 회의기록</h2>
<ul>
  <li> <b>회의 내용</b>
    <ul>
      <li>홈페이지 메인 페이지의 전반적인 분위기 논의 : 분위기있고 차분한 명도가 낮은 계열의 컬러사용</li>
      <li>커밋 메시지 규칙 설정 : [feat], [fix], [refactor], [aws]</li>
      <li>RDS를 제외한 초기배포 완료</li> <br>
    </ul>
  <li> <b>API 검토</b>
    <ul>
    <li><b>Logout, My Schedule Information</b> <br> 현재는 경로파라미터를 가져오고 있는 상태. <br> 추후에 인증과정을 거치면서 경로파라미터를 삭제할 예정</li> <br>
    <li><b>My Information</b> <br> 응답시 비밀번호 생략하기</li> <br>
    <li><b>Signup</b> <br> mongoDb에서 mysql처럼 id를 받아오는 것이 아니라서 임시적으로 경로 파라미터를 nickname으로 설정해 준 상태. <br> 만약 특정 id를 받아올 수 있는 상태일 경우 경로파라미터를 변경할 예정</li> <br>
    <li><b>Main Hashtag</b> <br> 좋아요를 받이 받아온 순으로 데이터를 불러오는 API로 재 선정</li> <br>
    <li><b>Save</b> <br> 요청으로 받아오는 상태가 데이터가 1개가 들어왔을때만 가능한 코드로 구현이 되어있는 상태. <br> 스케줄을 여러 개 받아올때의 경우도 생각해 볼 것</li> <br>
    <li><b>User Avartar</b> <br> 불필요한 API로 삭제할 필요가 있음.</li>
    </ul>
  </li>
  </li> <br>
  <li><b>계획</b>
    <ul><li><b>Backend</b> - mongoDB Atlas 조사</li></ul>
  </li>
</ul>
</details>

<details>
<summary>0️⃣7️⃣ 02월 23일(Tue) - (F) Figma Design / (B) 모듈화 및 스키마 작성</summary>
<h2>2월 23일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>박단비 - mongoDB와 mongoose에 대한 학습</li>
      <li>박수현 - multer에 대한 학습 및 정보 탐색</li>
      <li>정광묵 - 스케줄과 로그인 부분 피그마로 전반적인 디자인 구상</li>
      <li>이정환 - 회원가입 페이지 부분 피그마로 전반적인 디자인 구상</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 스케줄 페이지에서 북마크기능 추가로 Database에 추가하기로 결정</li>
      <li>(B) 모듈화 및 esLint 설치 완료</li>
      <li>(F) 스케줄 페이지에서 그리드부분 기능이 필수적이기 때문에 추가적인 학습 필요</li>
      <li>(F) 스케줄의 상단부분(썸네일) 상의후 변경</li>
      <li>(F) 기존에 로그인페이지가 모달창으로 구상되었으나 페이지로 변경하고 전반적인 디자인 변경</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>피그마 전반적인 디자인 구상 완료</li>
          <li>반응형 웹은 추후 시간이 남았을 경우에 작성할 예정</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>mongoDB 스키마 작성 </li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<br>

### 2주차 | 2월 24일 - 3월 2일

<details>
<summary>0️⃣8️⃣ 02월 24일(Wed) - (F) CSS / (B) Mainpage API</summary>
<h2>2월 24일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>프론트엔드 : wiki 업데이트 완료 후 마크업과 css 진행</li>
      <li>백엔드 : Gitbook에 작성한 API 검토 후 내용보강 및 mongoose에 대한 학습</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 오전에 스키마작성 완료 후 오후에 기능 구현 <ul><li>박단비 - top4 API, search API</li><li>박수현 - signup API</li></ul></li>
      <li>(F) 역할을 나누어 css 구현 <ul><li>정광묵 - 랜딩페이지</li><li>이정환 - 회원가입</li></ul></li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>css 구현</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>박단비 - API 구현</li>
          <li>박수현 - 현재 발생하는 에러 해결 후 signup API 구현</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>0️⃣9️⃣ 02월 25일(Thu) - (F) CSS / (B) Mainpage API</summary>
<h2>2월 25일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>프론트엔드 : 진행하고자 했던 페이지 css 구현 완료</li>
      <li>백엔드 <ul><li>박단비 - search API</li><li>박수현 - signup API</li></ul></li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 전날에 진행한 것 이어서 API를 작성할 예정</li>
      <li>(F) 이정환 - 검색결과페이지 CSS 구현중 그리드를 적용하는 것에 어려움을 겪고 있는 상태</li>
      <li>(F) 정광묵 - 반응형에 대해서 전반적인 내용 조사</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>이정환 - 그리드 적용</li>
          <li>정광묵 - 믹스인이라는 것을 통해 반응형 웹 작성</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>박단비 - search API 구현 완료 후 bookmark API 구현</li>
          <li>박수현 - signup API, oneSchedule API 구현 완료 후 modify API 구현</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣0️⃣ 02월 26일(Fri) - (F) CSS / (B) Schedule API</summary>
<h2>2월 26일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 검색결과 페이지에 데이터들의 글 간격을 유지할 수 있도록 구현</li>
      <li>(F) 정광묵 - 랜더링페이지에 전반적인 화면에 이벤트를 업데이트함</li>
      <li>(B) 박단비 - bookmark API 구현, 좋아요/싫어요 API 구현 중</li>
      <li>(B) 박수현 - modify API 구현, save API 인증과정에 대한 값은 배제한 상태로 구현</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) API 작성 <ul><li>박단비 - 좋아요/싫어요 API, myScheduleInfo API</li><li>박수현 - 좋아요/싫어요 API, myInformation API</li></ul></li>
      <li>(F) 이정환 - 그리드에 대한 전반적인 구현 및 메뉴바 설정</li>
      <li>(F) 정광묵 - 전반적인 로그인 css 구현</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>스케줄러와 마이페이지 css 주말내에 완료</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>박단비 - updateUserInfo API</li>
          <li>박수현 - unregister API, guestLogout API</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣1️⃣ 02월 27일(Sat) - (F) CSS / (B) Mypage API</summary>
<h2>2월 27일 기록</h2>
<ul>
  <li>프론트앤드 : 전반적인 css 디자인 다듬기</li>
  <li>백엔드 : 각자 맡은 API 작성 완료후 multer, social login, jwt 학습</li>
</ul>
</details>

<details>
<summary>1️⃣2️⃣ 02월 28일(Sun) - (F) CSS / (B) Mypage API</summary>
<h2>2월 28일 기록</h2>
<ul>
  <li>프론트앤드 : 전반적인 css 디자인 다듬기</li>
  <li>백엔드 : 각자 맡은 API 작성 완료후 multer, social login, jwt 학습</li>
</ul>
</details>

<details>
<summary>1️⃣3️⃣ 03월 01일(Mon) - (F) CSS구현 및 기능구현 / (B) Multer 적용하기</summary>
<h2>3월 1일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 스케줄러 CSS 작업 진행중</li>
      <li>(F) 정광묵 - css 구현 완료</li>
      <li>백엔드 <ul><li>API 구현 완료</li><li>multer, 소셜로그인, jwt 학습</li></ul></li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) multer적용을 시도해볼 예정</li>
      <li>(F) 정광묵 
        <ul>
          <li>마이페이지에서 회원정보를 가운데 정렬 상태에서 한쪽으로 정렬하는 것이 더욱 깔끔한 디자인이 될것 같다.</li>
          <li>마이페이지 스케줄 목록에 x버튼을 추가할 예정</li>
          <li>마이페이지 수정하기 버튼을 한 개만 할 것인지 여러개 할 것인지 고려</li>
          <li>마이페이지 login, signup 버튼대신 logout으로 변경 적용하기</li>
        </ul>
      </li>
      <li>(F) 이정환 - 레이아웃 구성 및 피드백 반영 후 스케줄러 css 작업 진행</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>피드백 반영</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>multer에서 이미지와 특정 정보를 동시에 보낼때 클라이언트로부터 어떠한 형식으로 받을지에 대해서 고민후 프론트엔드 팀원분들과 상의</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣4️⃣ 03월 02일(Tue) - (F) CSS구현 및 기능구현 / (B) JWT 토큰 이해 후 적용</summary>
<h2>3월 2일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 스케줄러 레이아웃 구현</li>
      <li>(F) 정광묵 - 피드백 반영 및 본격 리액드 기능 구현 시작</li>
      <li>백엔드 : multer와 관련된 API에 multer 직접 반영</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) JWT를 이용해 인증방식을 구현할 계획으로 일단은 accessToken을 작성한 후 추후에 refreshToken을 구현할 예정
        <ul>
          <li>선택1) 토큰의 만료시간을 페이로드를 통해서 확인한 후 상황에 맞춰서 특정 키와 토큰 값 넣어주기</li>
          <li>선택2) 일단 무조건 액세스토큰을 전송한 후 만약 만료되었을 경우 클라이언트에서 다시 리프레시 토큰을 받아 토큰 생성하기</li>
        </ul>
      </li>
      <li>(F) 이정환 
        <ul>
          <li>스케줄러 페이지에서 화면 비율이 큰 상태로 보여지는 상태로 비율을 줄인 상태로 보완할 예정</li>
          <li>스케줄을 추가한느 부호가 값자기 커진 상태로 원래대로 되돌릴 예정</li>
          <li>프로필 사진의 틀이 한쪽으로 기운상태로 가운데로 정렬할 필요가 있음</li>
          <li>상단에 버튼의 색이 어두운 관계로 밝은 계열로 변경할 예정</li>
        </ul>
      </li>
      <li>(F) 정광묵 - 로그인 CSS 구현중</li>
    </ul>
  </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>피드백 반영</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>카카오 API와 관련된 학습을 진행한 후 구현방법에 대해 각자 생각하기</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<br>

### 3주차 | 3월 3일 - 3월 9일

<details>
<summary>1️⃣5️⃣ 03월 03일(Wed) - (F) CSS구현 및 기능구현 / (B) 카카오 소셜로그인관련 API 작성</summary>
<h2>3월 3일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 검색결과 css, 스케줄러 css 구현</li>
      <li>(F) 정광묵 - 리액트 사용시에 발생하는 에러 핸들링 후 css 다듬기</li>
      <li>(B) 박단비 - 카카오 소셜로그인에 관련된 학습 및 토큰에 관련된 내용 학습</li>
      <li>(B) 박수현 - 카카오 API와 포스트맨을 이용해 카카오에서 사용자의 정보를 가져오는 연습 진행</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 전반적인 소셜 로그인 구현을 완료</li>
      <li>(B) 회원정보를 불러올때 경로파라미터로 가져오는 회원 id를 토큰을 사용하여 삭제 진행</li>
      <li>(F) 리프레시토큰을 서버로 부터 받아와 로컬스토리지에 담아보는 방식으로 코드를 작성할 계획</li>
      <li>(F) 파트별로 맡은 기능 구현</li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>이정환 - 중간에 스케줄에 커서를 올릴경우 스케줄이 확대되면서 주변의 스케줄 영역을 침법하는 오류 수정</li>
          <li>정광묵 - 회원가입 구현 완료 후 로그아웃 구현</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>프론트엔드와 소통후 지속적으로 에러 핸들링</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣6️⃣ 03월 04일(Thu) - (F) CSS구현 및 기능구현 / (B) JWT refreshToken 생성</summary>
<h2>3월 4일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 트렐로 관련 기능에 대한 학습</li>
      <li>(F) 정광묵 <ul><li>게스트로그아웃 구현</li><li>내정보 불러오기 구현중 서버에러로 멈춤</li></ul></li>
      <li>백엔드 : accessToken과 refreshToken에 대한 내용 학습</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) accessToken 작성 후 조건문을 사용해 refreshToken을 가져와 토큰갱신하는 방법으로 구현</li>
      <li>(B) 프론트엔드 팀원과 리액트에 대한 내용 검토</li>
      <li>(F) 이정환 - 트렐로 관련 내용 전반적으로 학습 완료</li>
      <li>(F) 정광묵
        <ul>
          <li>myInformation에서 발생한 500에러 원인 파악후 문제 해결</li>
          <li>회원 로그아웃, 게스트 로그아웃, 내정보 가져오기 구현</li>
        </ul>
      </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>이정환 - 검색결과 페이지 구현</li>
          <li>정광묵 - 토큰 생성 삭제 구현</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>배포와 관련된 내용 학습</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣7️⃣ 03월 05일(Fri) - (F) CSS구현 및 기능구현 / (B) https 초기 배포</summary>
<h2>3월 5일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>프론트엔드 : 팀원과 함께 css 구현한 페이지 리액트에 접목</li>
      <li>(B) 박단비 - https 사용 및 설정 방법에 대해서 학습</li>
      <li>(B) 박수현 
        <ul>
          <li>route53에 대한 내용 학습 및 영상 참고</li>
          <li>logout과 unregister에 대한 문법오류 해결</li>
        </ul>
      </li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) https로 간단한 서버 배포 완료</li>
      <li>(B) ec2 서버 재설정</li>
      <li>(F) 이정환 - 이사준비로 불참</li>
      <li>(F) 정광묵 - 백엔드 팀원들과 카카오 로그인 구현</li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>이정환 - 이사준비로 불참</li>
          <li>정광묵 - 마이페이지 정보 수정</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>배포시도</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣8️⃣ 03월 06일(Sat) - (F) CSS구현 및 기능구현 / (B) 배포</summary>
<h2>3월 6일 기록</h2>
<ul>
  <li>프론트앤드 : 작성한 페이지 리액트에 녹이기</li>
  <li>백엔드 : 초기배포시도</li>
</ul>
</details>

<details>
<summary>1️⃣9️⃣ 03월 07일(Sun) - (F) CSS구현 및 기능구현 / (B) 배포</summary>
<h2>3월 7일 기록</h2>
<ul>
  <li>프론트앤드 : 작성한 페이지 리액트에 녹이기</li>
  <li>백엔드 : 초기배포시도</li>
</ul>
</details>

<details>
<summary>2️⃣0️⃣ 03월 08일(Mon) - (F) CSS구현 및 기능구현 / (B) Atlas 연결 및 S3 에러 핸들링</summary>
<h2>3월 8일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 스케줄 페이지 구현을 위해 강의 시청후 실습</li>
      <li>(F) 정광묵 
        <ul>
          <li>비회원이 mypage 접근시 모달창이 띄워지도록 구현</li>
          <li>match.params, query-string을 이용한 URL 쿼리 세팅</li>
          <li>회원정보 (닉네임, 이메일, 비밀번호) 수정 모달창 제작</li>
          <li>회원탈퇴기능 구현</li>
          <li>회원정보 수정 구현완료</li>
        </ul>
      </li>
      <li>백엔드 : Atlas를 통해 mongoDB 연결 확인</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) .env로 인한 S3 업로드 문제 에러 핸들링</li>
      <li>(F) 이정환 - search 페이지 리액트화 및 mongoDB 연결</li>
      <li>(F) 정광묵
        <ul>
          <li>multer를 사용해 아바타 업로드 구현</li>
          <li>마이페이지 코드 간결하게 재 구성</li>
        </ul>
      </li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>각자 맡은 파트 리액트 구현</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>https 배포 학습</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>2️⃣1️⃣ 03월 09일(Tue) - (F) CSS구현 및 기능구현 / (B) Atlas 연결 및 S3 에러 핸들링</summary>
<h2>3월 9일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - search페이지에서 특정 값을 누르면 해당 페이지로 이동할 수 있도록 모달창 제작</li>
      <li>(F) 정광묵 
        <ul>
          <li>마이페이지 css 수정</li>
          <li>랜딩페이지 화면 크기에 맞게 new schedule 버튼이 생략될 수 있도록 설정</li>
        </ul>
      </li>
      <li>백엔드 : http/https 구현 방법에 대한 학습</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 초반에 http 구현은 문제없이 해결되었으나 https는 어려움을 겪고 있는 상태</li>
      <li>(F) 이정환 - search 페이지에 대한 피드백 반영할 예정</li>
      <li>(F) 정광묵 - 스케줄 페이지 css 구현</li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>팀원간에 서로 작성된 코드 리뷰진행</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>발생한 https 오류 대해 원인 파악</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<br>

### 4주차 | 3월 10일 - 3월 17일

<details>
<summary>2️⃣2️⃣ 03월 10일(Wed) - (F) CSS구현 및 기능구현 / (B) cloudFront 사용</summary>
<h2>3월 10일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환 - 부족한 부분에 대해 강의를 통해 학습 진행 후 코드 구현 시도</li>
      <li>(F) 정광묵 
        <ul>
          <li>간헐적으로 발생되는 오류 문제 해결</li>
          <li>schedule 페이지 반응형 제작</li>
        </ul>
      </li>
      <li>백엔드 : cloudFront에 대해서 조사 및 학습</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 데이터 전달에 대해 문제 있는 것으로 판단되어 스케줄 수정 및 저장 API 추가</li>
      <li>(B) https를 통해 서버와 S3를 제작하였으나 서로 연결이 되지 않고 있는 상황</li>
      <li>(F) 이정환 - 칸반보드의 기능을 스케줄 페이지에 추가할 수 있도록 구현하였으나 아직 값이 추가되지 않는 상황</li>
      <li>(F) 정광묵 - 스케줄페이지의 저장기능과 수정기능을 기반으로 플랜 하는 시간을 가짐</li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>각자 맡은 파트에 대한 코드 작성</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>서버와 버킷이 연결되지 않은 이유에 대한 문제 파악</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>2️⃣3️⃣ 03월 11일(Thu) - (F) CSS구현 및 기능구현 / (B) https 구현</summary>
<h2>3월 10일 회의기록</h2>
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>(F) 이정환
        <ul>
          <li>칸반보드 카드 추가때 발생한 오류 핸들링</li>
          <li>각 테마가 추가될 수 있도록 구현</li>
        </ul>
      </li>
      <li>(F) 정광묵 - 스케줄에 드래그앤 드롭을 거리게 하기 위해서 시도해보았으나 코드를 녹이는 과정에서 어려움 발생</li>
      <li>(B) 박단비 - 발생한 에러에 대해 문의해본 상태이나 주어진 답변으로 시도해보았지만 아직 해결되지 않았음</li>
      <li>(B) 박수현 - 발생하는 에러의 원인을 파악하기 위해 새로 버킷을 만들고 ec2를 생성해 코드가 제대로 돌아가는지 시도해봄.</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>(B) 배포과정에서 클라우드 프론트에서 캐시 기능으로 변경된 내용이 적용되지 않았다는 것을 파악한 후 문제 해결</li>
      <li>(F) 이정환 - 리덕스에 대한 강의로 학습 후 검색기능을 리덕스로 구현하는 것을 시도해볼 예정</li>
      <li>(F) 정광묵 - 드래그앤 드롭에 관련한 문제를 해결해볼 예정</li> <br>
  <li> <b>계획</b>
    <ul>
      <li><b>프론트엔드</b>
        <ul>
          <li>각자 맡은 파트에 대한 코드 작성</li>
        </ul>
      </li>
      <li> <b>백엔드</b>
        <ul>
          <li>위키 작성</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>
<br>