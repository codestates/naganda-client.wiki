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
<ul>
  <li> <b>전날 진행상황</b>
    <ul>
      <li>박단비 : mongoDB와 mongoose에 대한 학습</li>
      <li>박수현 : multer에 대한 학습 및 정보 탐색</li>
      <li>정광묵 : 스케줄과 로그인 부분 피그마로 전반적인 디자인 구상</li>
      <li>이정환 : 회원가입 페이지 부분 피그마로 전반적인 디자인 구상</li>
    </ul>
  </li> <br>
  <li> <b>회의 내용</b>
    <ul>
      <li>스케줄 페이지에서 북마크기능 추가로 Database에 추가하기로 결정</li>
      <li>(F) 스케줄 페이지에서 그리드부분 기능이 필수적이기 때문에 추가적인 학습 필요</li>
      <li>스케줄의 상단부분(썸네일) 상의후 변경</li>
      <li>기존에 로그인페이지가 모달창으로 구상되었으나 페이지로 변경하고 전반적인 디자인 변경</li>
      <li>백엔드 파트 모듈화 및 esLint 설치 완료</li>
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

<details>
<summary>0️⃣8️⃣ 2021-02-24 (Wed)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>wiki 업데이트 완료</li>
          <li>마크업과 css진행중</li>
        </ul>
      </li>
      <li> 백엔드
        <ul>
          <li>mongoose에 대한 학습</li>
          <li>Gitbook에 작성한 API 검토후 내용 보강</li>
        </ul>
      </li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드 : 각 파트에 맞춰서 css 진행
        <ul>
          <li>정광묵님 - 랜딩페이지 css 구현</li>
          <li>이정환님 - 회원가입 css 구현</li>
        </ul>
      </li>
      <li>백엔드 : 오전에 스키마작성 완료 후 오후에 기능구현
        <ul>
          <li>박단비님 - top4 API 구현 완료 후 search API 구현</li>
          <li>박수현님 - signup API 구현</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>0️⃣9️⃣ 2021-02-25 (Thu)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>각자 진행하고자 했던 페이지 css 구현 완료</li>
        </ul>
      </li>
      <li> 백엔드
        <ul>
          <li>박단비님 - search API 구현중</li>
          <li>박수현님 - 전날 발생했던 에러 처리 후 signup API 구현중</li>
        </ul>
      </li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>2주차 회고작성 및 회고에 대한 리뷰 작성</li>
      <li>프론트엔드
        <ul>
          <li>정광묵님 - 반응형에 대해서 전반적인 내용 조사후 믹스인이라는 것을 통해 반응형 웹을 만들예정</li>
          <li>이정환님 - 검색결과페이지 css 구현중 그리드를 적용하는것에 어려움을 겪었으나 추후에 잘 활용할 예정</li>
        </ul>
      </li>
      <li>백엔드 : 전날에 진행한것 이어서 API 작성
        <ul>
          <li>박단비님 - search API 구현완료후 bookmark API 구현중</li>
          <li>박수현님 - signup API, oneSchedule API 구현 완료 후 modify API 구현 예정</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣0️⃣ 2021-02-26 (Fri)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 검색결과 페이지에 데이터들의 글 간격을 유지하도록 구현</li>
          <li>정광묵님 - 랜더링페이지에 전반적인 화면에 이벤트를 업데이트함</li>
        </ul>
      </li>
      <li> 백엔드
        <ul>
          <li>박단비님 - bookmark API 구현, 좋아요/싫어요 API 구현중 스키마에 대한 오류로 생각할 가짐</li>
          <li>박수현님 - modify API 구현, save API 작성중 토큰에 대한 값은 배제한 상태로 구현</li>
        </ul>
      </li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드 : 스케줄러와 마이페이지 css를 주말내에 완료할 예정
        <ul>
          <li>정광묵님 - 전반적인 로그인 css 구현</li>
          <li>이정환님 - 그리드에 대한 전반적인 구현 및 메뉴바 설정</li>
        </ul>
      </li>
      <li>백엔드 : 각자 맡은 API 작성
        <ul>
          <li>박단비님 - 좋아요/싫어요 API, myScheduleInfo API 구현 완료, 회원정보 수정 API 구현 예정</li>
          <li>박수현님 - 좋아요/싫어요 API, myInformation API 구현 완료, unregister API, guestLogout API 구현 예정</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣1️⃣ 2021-02-27 (Sat)</summary>
<ul>
  <li>프론트앤드 : 전반적인 css 디자인 다듬기</li>
  <li>백엔드 : 각자 맡은 API 작성 완료후 multer, social login, jwt 학습</li>
</ul>
</details>

<details>
<summary>1️⃣2️⃣ 2021-02-28 (Sun)</summary>
<ul>
  <li>프론트앤드 : 전반적인 css 디자인 다듬기</li>
  <li>백엔드 : 각자 맡은 API 작성 완료후 multer, social login, jwt 학습</li>
</ul>
</details>

<details>
<summary>1️⃣3️⃣ 2021-03-01 (Mon)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 스케줄러 css 작업 진행중</li>
          <li>정광묵님 - 맡은 파트 css 구현 완료</li>
        </ul>
      </li>
      <li> 백엔드 : 맡은 API 구현 완료, multer, social login, jwt 학습</li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님
            <ol>
              <li>마이페이지 회원정보 가운데 정렬보단 한쪽으로 정렬하는 것이 깔끔한 디자인이 될 듯</li>
              <li>마이페이지 스케줄 목록에 x버튼 추가할 예정</li>
              <li>마이페이지 수정하기 버튼을 한개만 할 것인지 여러개 할 것인지 고려해보도록 할 예정</li>
              <li>마이페이지 login, signup 버튼 대신 logout으로 변경적용</li>
            </ol>
          </li>
          <li>이정환님 - 스케줄러 css파트 작업진행 (레이아웃 구성 및 피드백 반영)</li>
        </ul>
      </li>
      <li>백엔드
        <ol>
          <li>multer 적용하기</li>
          <li>multer에서 이미지와 특정 정보를 동시에 보낼때 클라이언트로 부터 어떠한 형식으로 받을지에 대해서 프론트엔드 팀원분들과 상의후에 결정할 예정</li>
        </ol>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣4️⃣ 2021-03-02 (Tue)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 스케줄러 레이아웃 구현</li>
          <li>정광묵님 - 피트백내용을 반영시켜 페이지 보안 완료 후 현재 작업해온 페이지를 리액트와 접목시키기 시작하였음</li>
        </ul>
      </li>
      <li> 백엔드 : multer와 관련된 API 구현 완료</li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님 - 전반적인 로그인 css 구현</li>
          <li>이정환님 - 스케줄러 css 구현완료 후, 랜딩페이지 css와 검색결과 css를 완료할 예정
            <ol>
              <li>스케줄러 페이지에서 화면 비율이 큰 상태로 보여져서 비율을 줄인 상태로 보완할 예정</li>
              <li>스케줄을 추가하는 부호가 갑자기 커진 상태로 원래 상태로 되돌릴 예정</li>
              <li>프로필 사진의 틀이 한쪽으로 기운상태로 가운데로 정렬할 필요가 있음</li>
              <li>상단에 버튼의 색 밝은 계열의 색상으로 변경을 희망함</li>
            </ol>
          </li>
        </ul>
      </li>
      <li>백엔드 : 카카오 API와 관련한 학습을 진행한 후 구현방법에 대해 각자 생각을 가질 예정
        <ul>
          <li>전반적인 token 구현을 어느정도 마친 상태이나 아직 refreshToken 구현을 진행하지 않은 상태로 인증과정에서 어떠한 방식으로 토큰을 주고받을지에 대한 것은 프론트엔드분들과 상의 후 결정
            <ol>
              <li>선택1) 토큰의 만료시간을 페이로드를 통해서 확인한 다음에 상황에 맞춰서 특정 키와 토큰값을 넣어주기</li>
              <li>선택2) 일단 무조건 액세스토큰을 전송한 후 만약 만료되었을 경우 클라이언트에서 다시 리프레시 토큰을 받아 토큰을 생성하기</li>
            </ol>
          </li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<br>

<details>
<summary>1️⃣5️⃣ 2021-03-03 (Wed)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 검색결과 css구현 후 스케줄러 css구현</li>
          <li>정광묵님 - 리액트사용시에 발생하는 에러핸들링 후 전반적인 css를 조금씩 다듬기</li>
        </ul>
      </li>
      <li> 백엔드
        <ul>
          <li>박단비님 - 카카오 소셜로그인에 관련된 학습 및 token에 관련된 내용에 대해 구체적으로 학습시간을 가짐</li>
          <li>박수현님 - 카카오 API와 포스트맨을 이용해 카카오에서 사용자의 정보를 가져오는 연습 진행</li>
        </ul>
      </li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님 - 리프레시토큰을 서버로부터 받아와 로컬스토리지에 담아오는 방법을 이용해 로그인 구현을 완료하였으며, 리액트를 통해 회원가입구현도 완료하였으며, 로그아웃을 구현할 예정 </li>
          <li>이정환님 - 중간에 스케줄에 커서를 올릴 경우 스케줄이 확대되는데 주변의 스케줄의 영역을 침범하는 이벤트를 수정하는 시간을 가져볼 예정</li>
        </ul>
      </li>
      <li>백엔드 : 초기에 설정한 경로파라미터를 jwt에 가져오는 정보를 통해 경로파라미터를 삭제하였으며, 소셜로그인, 버킷관리 등 전반적인 구현 완료로 이후에 클라이언트와 소통후 에러를 지속적으로 관리할 예정</li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣6️⃣ 2021-03-04 (Thu)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 트렐로 관련 기능에 대한 학습</li>
          <li>정광묵님 - 게스트 로그아웃 구현, 내정보 불러오는 중 500에러 발생으로 구현 멈춤</li>
        </ul>
      </li>
      <li> 백엔드 : accessToken과 refreshToken에 대한 내용 학습</li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님
            <ul>
              <li>myInformation에서 발생한 500에러 원인 파악후 문제 해결</li>
              <li>유저로그아웃, 게스트 로그아웃, 내정보 가져오기 구현완료</li>
              <li>저녁에 토큰을 생성및 삭제하는 과정을 구현을 완료할 예정</li>
            </ul>
          </li>
          <li>이정환님
            <ul>
              <li>트렐로 관련 내용 전반적으로 학습 완료</li>
              <li>저녁에 검색결과 페이지를 리액트로 구현할 예정</li>
            </ul>
          </li>
        </ul>
      </li>
      <li>백엔드
        <ul>
          <li>accessToken과 refreshToken에 관련된 코드 구현완료</li>
          <li>프론트엔드 팀원분들과 리액트에 대한 내용 검토</li>
          <li>내일부터 배포를 시도해 볼 예정</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣7️⃣ 2021-03-05 (Fri)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 팀원과 함께 css 구현한 페이지 리액트에 접목시킴</li>
          <li>정광묵님 - 팀원과 함께 css 구현한 페이지 리액트에 접목시킴, 카카오 로그인 구현에 어려움 발생</li>
        </ul>
      </li>
      <li> 백엔드
        <ul>
          <li>박단비님 - https사용 설정 방법에 대해서 학습</li>
          <li>박수현님 - route53에 대한 내용 학습 및 영상 참고, logout과 unregister에 대한 문법오류 해결</li>
        </ul>
      </li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님
            <ul>
              <li>카카오 로그인 구현 완료</li>
              <li>저녁에 마이페이지 정보를 수정하는 것을 구현할 예정</li>
            </ul>
          </li>
          <li>이정환님 - 이사준비로 불참</li>
        </ul>
      </li>
      <li>백엔드
        <ul>
          <li>https 구현 완료</li>
          <li>ec2 서버 재설정</li>
          <li>주말에 조금 배포를 시도할 예정</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>1️⃣8️⃣ 2021-03-06 (Sat)</summary>
<ul>
  <li>프론트앤드 : 작성한 페이지 리액트에 녹이기</li>
  <li>백엔드 : 초기배포시도</li>
</ul>
</details>

<details>
<summary>1️⃣9️⃣ 2021-03-07 (Sun)</summary>
<ul>
  <li>프론트앤드 : 작성한 페이지 리액트에 녹이기</li>
  <li>백엔드 : 초기배포시도</li>
</ul>
</details>

<details>
<summary>2️⃣0️⃣ 2021-03-08 (Mon)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - 스케줄 페이지 구현을 위해 강의를 시청후 학습하는 시간을 가짐</li>
          <li>정광묵님
            <ol>
              <li>비회원 mypage 접근시 모달창 (pop-up component) 제작</li>
              <li>match.params, query-string 을 이용한 mypage 접속 시 URL 쿼리 세팅</li>
              <li>회원정보 (닉네임, 이메일, PW) 수정 모달창 제작</li>
              <li>회원탈퇴 모달창 제작</li>
              <li>회원탈퇴기능 구현 완료 (500 Error)</li>
              <li>회원정보 수정기능 구현 완료</li>
            </ol>
          </li>
        </ul>
      </li>
      <li> 백엔드 : 아틀라스를 통해 mongoDB 연결 확인</li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님
            <ol>
              <li>multer를 사용해 아바타 업로드구현</li>
              <li>마이페이지 코드 간결하게 재 구성</li>
            </ol>
          </li>
          <li>이정환님 - search 페이지 리액트화 및 mongoDB 연결</li>
        </ul>
      </li>
      <li>백엔드 : S3에 대한 업로드 문제 헬프데스크에 질문 요청 후 문제 해결
      </li>
    </ul>
  </li>
</ul>
</details>

<details>
<summary>2️⃣1️⃣ 2021-03-09 (Tue)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - search페이지의 값 하나를 누를때 해당 페이지로 이동할 수 있도록 모달창으로 들어갈 수 있도록 설정</li>
          <li>정광묵님 - 마이페이지 css 수정, 랜딩페이지 화면크기에 맞게 new schedule 버튼 생략가능 설정</li>
        </ul>
      </li>
      <li> 백엔드 : http/https 구현 방법에 대한 학습</li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님 - 스케줄 페이지 디자인 내일까지 작성할 예정</li>
          <li>이정환님 - search 페이지에 대한 약간의 피드백 반영 및 추후에 팀원과 대화를 통해 작성할 예정</li>
        </ul>
      </li>
      <li>백엔드 : http에 대한 연결은 잘 진행되지만 https는 아직 해결하지 못한 상태</li>
    </ul>
  </li>
</ul>
</details>

<br>

<details>
<summary>2️⃣2️⃣ 2021-03-10 (Wed)</summary>
<ul>
  <li> 전날 진행상황
    <ul>
      <li>프론트 엔드
        <ul>
          <li>이정환님 - schedule 페이지 구현을 위해 관련 강의 학습 후 코드 구현 시도</li>
          <li>정광묵님 - 간헐적으로 나타나는 오류 문제 해결 및 schedule 페이지 반응형으로 전반적으로 구현</li>
        </ul>
      </li>
      <li> 백엔드 : cloudfront에 대해서 조사</li>
    </ul>
  </li>
  <li> 회의 내용
    <ul>
      <li>프론트엔드
        <ul>
          <li>정광묵님 - 스케줄페이지의 저장기능과 수정기능을 구현하기 위해 플랜</li>
          <li>이정환님 - 칸반보드의 기능을 스케줄 페이지에 추가하는 시도를 하였으며, 아직 값을 추가하는 것은 설정이 안된 상태로 이후는 추가적으로 수정할 예정</li>
        </ul>
      </li>
      <li>백엔드 : 스케줄 수정 및 저장 API 추가 및 https를 통해 서버와 s3를 만들기는 했으나 아직 서로 연결이 되지 않아 계속 시도해볼 예정</li>
    </ul>
  </li>
</ul>
</details>
