### 박단비(@risha939 | Backend) <a href="https://github.com/risha939"><img src="https://img.shields.io/badge/Github-risha939-blue?style=flat&logo=github" style="height : auto; margin-left : 10px; margin-right : 10px;"></a> <a href="https://velog.io/@risha939"><img src="https://img.shields.io/badge/Blog-risha939-orange?logo=Blogger"></a>

`성공적인 서비스의 시작은 팀이다` 4주 프로젝트를 진행하면서 팀의 중요성을 많이 느낀 시간이였습니다. 부족한 부분을 서로 보완해주고 같이 맞춰나가며 조심하고 양보하는 태도가 저희 팀을 탄탄하게 해준 원동력 같습니다. 새로운 스택과 모듈을 사용하면서 많은 어려움과 시행착오가 있었지만 팀원과 같이 학습하고 교류하면서 스택과 모듈의 이해가 깊어지고 각각의 매력을 더욱 느낄수 있는 시간이였습니다. 특히 AWS CloudFront를 사용하여 배포하는 과정에서 해당 서비스가 어떤 역할을 해주는지 막연하게 생각을 하고 진행을 했었는데, 서비스를 좀 더 이해하고 사용했으면 삽질의 시간이 줄었을꺼 같아 아쉬움이 컸습니다. 이번 플젝을 진행하면서 각각 팀원들의 강점을 보며 많이 배웠는데요! 새로운 스택과 모듈을 공부할때 넓게 공부하고 실습하며 정리를 꼼꼼히 해주신 수현님, 항상 열정 넘치고 끝까지 포기하지 않고 진행을 하여 결과물을 가져오시던 광묵님, 구현할 기능을 열심히 공부하고 코드에 녹여내고자 노력하셨던 정환님 매일매일이 놀랍고 즐거웠으며, 많은걸 깨닫고 얻어가는 시간이였습니다

<details>
<summary>Work Log</summary>
<ul>
  <li><strong>Position</strong> : Back-End</li>
  <li>
    <span><strong>Stack</strong></span>
    <ul>
      <li>
        nodejs, express, Javascript, mongoDB, mongoose, mongoDB Atlas
      </li>
      <li>
        AWS : EC2, S3, CloudFront, Route 53, Certificate Manager
      </li>
    </ul>
  </li>
  <li>
    <span><strong>Contributions</strong></span>
    <ol>
      <li>모듈화 및 esLint셋팅
        <ul>
          <li>프로젝트 개발환경 셋팅 및 모듈 설치</li>
          <li>esLint로 문법 통일화</li>
        </ul>
      </li>
      <li>mongoose를 이용해 mongoDB 스키마 제작
        <ul>
          <li>noSQL인 mongoDB를 mongoose를 통해 틀 지정</li>
        </ul>
      </li>
      <li>jsonwebtoken(JWT) 설정
        <ul>
          <li>JWT를 통해 인증구현</li>
          <li>액세스토큰과 리프레시토큰을 생성해 토큰을 생성하고 갱신할 수 있도록 함</li>
        </ul>
      </li>
      <li>multer 적용
        <ul>
          <li>회원정보를 수정하고 관리하는 과정에서 이미지를 업로드 및 변경할 수 있도록 관리</li>
          <li>스케줄을 생성할 때 썸네일을 추가하거나 변경할 수 있도록 관리</li>
          <li>업로드되는 이미지가 multer-s3모듈을 통해 S3 버킷에 업로드 될 수 있도록 설정</li>
        </ul>
      </li>
      <li>POST | kakao Login
        <ul>
          <li>kakao API 를 이용하여 유저정보 요청 후 DB에 저장</li>
          <li>로그인시 액세스토큰과 리프레시토큰이 생성</li>
          <li>users 컬렉션에서 데이터 조회</li>
        </ul>
      </li>
      <li>GET | Main Like
        <ul>
          <li>Main Like API</li>
          <li>Schedule 컬렉션에서 좋아요 제일 높은 4개의 데이터 조회</li>
        </ul>
      </li>
      <li>GET | Search
        <ul>
          <li>Search API</li>
          <li>Schedule 컬렉션에서 검색어 데이터 조회</li>
        </ul>
      </li>
      <li>GET | My Schedule Information
        <ul>
          <li>My Schedule Information API</li>
          <li>미들웨어 인증 작동</li>
          <li>Schedule 컬렉션에서 해당유저 데이터 조회</li>
        </ul>
      </li>
      <li>PATCH | Modify My Information
        <ul>
          <li>Modify My Information API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에서 데이터 업데이트</li>
        </ul>
      </li>
      <li>DELETE | Remove My Schedule
        <ul>
          <li>Remove My Schedule API</li>
          <li>미들웨어 인증 작동</li>
          <li>Schedule 컬렉션에서 데이터 삭제</li>
        </ul>
      </li>
      <li>PATCH | Best And Worst
        <ul>
          <li>좋아요/싫어요 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에서 데이터 업데이트</li>
        </ul>
      </li>
      <li>GET | Book Mark
        <ul>
          <li>Book Mark API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에서 데이터 조회</li>
        </ul>
      </li>
    </ol>
  </li>
</details>

<br>

### 박수현(@psh0121 | Backend) <a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=flat&logo=github" style="height : auto; margin-left : 10px; margin-right : 10px;"></a> <a href="https://onelight-stay.tistory.com"><img src="https://img.shields.io/badge/Blog-psh0121-orange?logo=Blogger"></a>

`일단 한번 부딪혀 보자` 이전에 첫 프로젝트를 진행하면서 내 스스로가 항상 부족하다고 생각했기 때문에 팀원들과 의견을 주고받을때 소극적으로 행동 했었습니다. 하지만 두번째 프로젝트를 진행하면서 팀원들간에 소통이 굉장히 중요하다는 것을 느꼈고, 스스로 부족하다고 판단내리기 전에 적극적으로 의견을 제시하고 부족한 부분을 공부해나가는것이 매우 중요하다는 것을 깨닫게 되었습니다. 이번에 mongoDB와 mongoose라는 새로운 스택을 사용하기전에 도전한다는 것에 대해 두려움이 있었는데 팀원과 소통하면서 학습하는 과정에서 이것저것 시도해보면서 새로운 스택만의 매력을 느낄 수 있었고 시야를 넓힐 수 있는 좋은 기회였던 것 같습니다.

<details>
<summary>Work Log</summary>
<ul>
  <li><strong>Position</strong> : Back-End</li>
  <li>
    <span><strong>Stack</strong></span>
    <ul>
      <li>
        nodejs, express, Javascript, mongoDB, mongoose, mongoDB Atlas
      </li>
      <li>
        AWS : EC2, S3, CloudFront, Route 53, Certificate Manager
      </li>
    </ul>
  </li>
  <li>
    <span><strong>Contributions</strong></span>
    <ol>
      <li>모듈화 및 esLint셋팅
        <ul>
          <li>프로젝트 개발환경 셋팅 및 모듈 설치</li>
          <li>esLint로 문법 통일화</li>
        </ul>
      </li>
      <li>mongoose를 이용해 mongoDB 스키마 제작
        <ul>
          <li>noSQL인 mongoDB를 mongoose를 통해 틀 지정</li>
        </ul>
      </li>
      <li>jsonwebtoken(JWT) 설정
        <ul>
          <li>JWT를 통해 인증구현</li>
          <li>액세스토큰과 리프레시토큰을 생성해 토큰을 생성하고 갱신할 수 있도록 함</li>
        </ul>
      </li>
      <li>multer 적용
        <ul>
          <li>회원정보를 수정하고 관리하는 과정에서 이미지를 업로드 및 변경할 수 있도록 관리</li>
          <li>스케줄을 생성할 때 썸네일을 추가하거나 변경할 수 있도록 관리</li>
          <li>업로드되는 이미지가 multer-s3모듈을 통해 S3 버킷에 업로드 될 수 있도록 설정</li>
        </ul>
      </li>
      <li>POST | Signup
        <ul>
          <li>회원가입 API</li>
          <li>유효성 검사</li>
          <li>users 컬렉션에 데이터 추가</li>
        </ul>
      </li>
      <li>POST | Login
        <ul>
          <li>로그인 API</li>
          <li>로그인시 액세스토큰과 리프레시토큰이 생성</li>
          <li>users 컬렉션에 데이터 조회</li>
        </ul>
      </li>
      <li>POST | Guest Login
        <ul>
          <li>게스트로그인 API</li>
          <li>로그인시 액세스토큰과 리프레시토큰이 생성</li>
          <li>users 컬렉션에 데이터 추가</li>
        </ul>
      </li>
      <li>DELETE | Logout
        <ul>
          <li>게스트로그아웃 API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에 데이터 삭제</li>
        </ul>
      </li>
      <li>GET | My Information
        <ul>
          <li>내정보 불러오기 API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에 데이터 조회</li>
        </ul>
      </li>
      <li>DELETE | Unregister User
        <ul>
          <li>회원탈퇴 API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에 데이터 삭제</li>
        </ul>
      </li>
      <li>POST | Save Head / Save Body
        <ul>
          <li>스케줄 저장 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에 데이터 추가</li>
        </ul>
      </li>
      <li>PUT | Modify Head / Modify Body
        <ul>
          <li>스케줄 수정 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에 데이터 업데이트</li>
        </ul>
      </li>
      <li>PATCH | Best And Worst
        <ul>
          <li>좋아요/싫어요 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에 데이터 업데이트</li>
        </ul>
      </li>
    </ol>
  </li>
</details>

<br>


### 이정환(@ JuicyJerry | Backend) <a href="https://github.com/JuicyJerry"><img src="https://img.shields.io/badge/Github-JuicyJerry-blue?style=flat&logo=github" style="height : auto; margin-left : 10px; margin-right : 10px;"></a> <a href="https://juicyjerry.tistory.com"><img src="https://img.shields.io/badge/Blog-JuicyJerry-orange?logo=Blogger"></a>

**`마감을 못 지키는 프론트 개발자`**
이번 4주 프로젝트에서 프론트엔트 파트를 맡은 전 한 가지 목표가 있었습니다. "기획 단계에서 구상한 디자인과 기능들을 그동안 익혔던 스택들을 이용해 기한내 구현해보자" 라는 목표이었습니다. 호기롭게 설정한 목표와는 다르게 현실적으로 저는 원하는 목표를 이루지 못 했습니다. 프론트엔트 2명 중 1명으로서 4개의 주요 페이지 중 스케줄을 관리하는 페이지와 검색 결과 페이지의 css와 기능 구현을 맡게되었습니다. 2주 프로젝트에서 css에 필요한 스킬과 지식이 부족함을 느끼게 되어 팀원과 저는 함께 flexbox와 grid 관한 동영상 강의를 학습하였고 곧바로 레이아웃을 만들 때에 적용하였습니다. 하지만 예상 외로 저에게 짧은 기간 안에서 새로운 개념을 익혀 곧바로 적용한다는 것은 순탄하지 않았습니다. 다양한 삽질을 하게 되었고 css 작업에 대한 예상 작업 기간을 넘겨 추후 일정에 대해 더욱 압박을 받게 되는 상황을 겪게 되었습니다. 또한, 기능 구현 기간 중 해결이 잘 안되는 이슈들을 스스로 해결해보려고 며칠간 몰두 하다가 결국 해결 못 하고 팀원들의 도움을 받아 이슈들을 해결해보기도 하였습니다. 이런 예상치 못한 일들이 하나 둘 쌓여 시간 관계상 기획했던 세세한 부분까지 구현을 못 하게 되었고 팀원에게나 스스로에게 떳떳하지 못한 일원, 도움이 못 드린 거 같아 아쉬움과 미안함을 느껴보기도 했으며 스택에 관한 숙련도의 부족함과 어려움이 닥친 상황에서 동료와 적극적인 소통의 필요성을 느꼈던 4주간의 우여곡절한 시간이었습니다. 비단 만족스러운 결과물을 만들어내지 못 하였지만 이런 경험을 토대로 앞으로 더욱 성장할 수 있는 초석을 마련해둔 것이라고 생각을 하여 포기하지 않고 도전해나가겠습니다.  

<details>
<summary>Work Log</summary>
<ul>
  <li><strong>Position</strong> : Back-End</li>
  <li>
    <span><strong>Stack</strong></span>
    <ul>
      <li>
        nodejs, express, Javascript, mongoDB, mongoose, mongoDB Atlas
      </li>
      <li>
        AWS : EC2, S3, CloudFront, Route 53, Certificate Manager
      </li>
    </ul>
  </li>
  <li>
    <span><strong>Contributions</strong></span>
    <ol>
      <li>모듈화 및 esLint셋팅
        <ul>
          <li>프로젝트 개발환경 셋팅 및 모듈 설치</li>
          <li>esLint로 문법 통일화</li>
        </ul>
      </li>
      <li>mongoose를 이용해 mongoDB 스키마 제작
        <ul>
          <li>noSQL인 mongoDB를 mongoose를 통해 틀 지정</li>
        </ul>
      </li>
      <li>jsonwebtoken(JWT) 설정
        <ul>
          <li>JWT를 통해 인증구현</li>
          <li>액세스토큰과 리프레시토큰을 생성해 토큰을 생성하고 갱신할 수 있도록 함</li>
        </ul>
      </li>
      <li>multer 적용
        <ul>
          <li>회원정보를 수정하고 관리하는 과정에서 이미지를 업로드 및 변경할 수 있도록 관리</li>
          <li>스케줄을 생성할 때 썸네일을 추가하거나 변경할 수 있도록 관리</li>
          <li>업로드되는 이미지가 multer-s3모듈을 통해 S3 버킷에 업로드 될 수 있도록 설정</li>
        </ul>
      </li>
      <li>POST | Signup
        <ul>
          <li>회원가입 API</li>
          <li>유효성 검사</li>
          <li>users 컬렉션에 데이터 추가</li>
        </ul>
      </li>
      <li>POST | Login
        <ul>
          <li>로그인 API</li>
          <li>로그인시 액세스토큰과 리프레시토큰이 생성</li>
          <li>users 컬렉션에 데이터 조회</li>
        </ul>
      </li>
      <li>POST | Guest Login
        <ul>
          <li>게스트로그인 API</li>
          <li>로그인시 액세스토큰과 리프레시토큰이 생성</li>
          <li>users 컬렉션에 데이터 추가</li>
        </ul>
      </li>
      <li>DELETE | Logout
        <ul>
          <li>게스트로그아웃 API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에 데이터 삭제</li>
        </ul>
      </li>
      <li>GET | My Information
        <ul>
          <li>내정보 불러오기 API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에 데이터 조회</li>
        </ul>
      </li>
      <li>DELETE | Unregister User
        <ul>
          <li>회원탈퇴 API</li>
          <li>미들웨어 인증 작동</li>
          <li>users 컬렉션에 데이터 삭제</li>
        </ul>
      </li>
      <li>POST | Save Head / Save Body
        <ul>
          <li>스케줄 저장 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에 데이터 추가</li>
        </ul>
      </li>
      <li>PUT | Modify Head / Modify Body
        <ul>
          <li>스케줄 수정 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에 데이터 업데이트</li>
        </ul>
      </li>
      <li>PATCH | Best And Worst
        <ul>
          <li>좋아요/싫어요 API</li>
          <li>미들웨어 인증 작동</li>
          <li>schedules 컬렉션에 데이터 업데이트</li>
        </ul>
      </li>
    </ol>
  </li>
</details>

<br>

### 정광묵(@seolleung2 | Backend) <a href="https://github.com/seolleung2"><img src="https://img.shields.io/badge/Github-seolleung2-blue?style=flat&logo=github" style="height : auto; margin-left : 10px; margin-right : 10px;"></a> <a href="https://dev-seolleung2.netlify.app"><img src="https://img.shields.io/badge/Blog-seolleung2-orange?logo=Blogger"></a>

2주 간의 프로젝트를 마치고 여러 가지 감정이 교차했습니다. CSS 를 좀 더 잘하고 싶다는 욕구가 그 첫 번째 였고 두 번째는 보다 적극적으로 의견을 제시하고 참여하자 라는 생각이였습니다.그런 의미에서 이번 4주간의 프로젝트는 확실히 2주 프로젝트와는 달랐습니다.
함께 진행하는 팀원님과 함께 CSS 강의를 듣고 Flexbox 와 Grid 에 대한 보다 심도 깊은 이해를 할 수 있었으며, 보다 서비스다운 것을 지향하기 위해 디자인 협업 툴인 Figma 를 시의 적절하게 사용해 저희 서비스의 밑그림을 명확히 할 수 있었습니다.
마크업과 CSS 를 진행하면서 스스로가 놀랄 만큼의 발전을 꾀할 수 있었으며, 백엔드 팀원 분들과의 협업을 통해 오류를 찾아 나가고 함께 해결해 나가는 과정에서 정말 큰 기쁨과 열정을 느꼈습니다.
Redux 를 이용한 사용자의 상태와 액션 (로그인, 회원가입 등) 을 관리 해보는 시도와 적용을 해 볼 수 있어서 좋은 공부가 되었습니다. 하지만 스케줄러 페이지를 진행해 나가면서 코드 적용에 어려움을 겪어보면서, Redux 패턴 에 대해 보다 더 심도 깊은 학습이 필요하겠다는 교훈을 얻었습니다.
어렵지만 포기하지 않고 조금씩 앞으로 나아가는, 그리고 그 속에서 즐거움을 느낄 줄 아는 멋진 개발자가 되고 싶습니다.

<details>
<summary>Work Log</summary>
<ul>
  <li><strong>Position</strong> : Front-End</li>
  <li>
    <span><strong>Stack</strong></span>
    <ul>
      <li>
        React, Hooks, Redux, Sass (Scss), HTML, CSS, Javascript, React-beautiful-dnd
      </li>
    </ul>
  </li>
  <li>
    <span><strong>Contributions</strong></span>
    <ol>
      <li>Figma 로 전반적인 디자인 구상
        <ul>
          <li>개발할 서비스의 대략적인 색감과 레이아웃을 확정함</li>
          <li>별도 CSS 학습을 통해 Flexbox 와 Grid 에 대한 이해도를 높임</li>
        </ul>
      </li>
      <li>HTML, SCSS 를 통한 마크업 및 CSS 진행
        <ul>
          <li>웹앱 번들러 Parcel 을 이용한 마크업 테스트 진행</li>
          <li>SCSS 의 변수 설정, Reset CSS, 반응형 웹 을 위한 mixin 설정</li>
          <li>메인 랜딩페이지, 회원가입 및 로그인, 마이페이지, 스케줄러 파트 진행</li>
          <li>회원가입과 로그인 페이지를 한 화면에 구현</li>
        </ul>
      </li>
      <li>React Page 에 마크업 사항 적용
        <ul>
          <li>svg 파일을 리액트에 사용하기 위한 svgr/webpack, webpack-cli, url-loader 설치 및 config 설정</li>
          <li>esLint 와 prettierrc 초기 세팅 진행</li>
        </ul>
      </li>
      <li>페이지마다 헤더 및 푸터 그리고 버튼 생성, 스크롤시 고정된 채로 애니메이션 효과 구현
        <ul>
          <li>마우스 스크롤 이벤트 시 나타나는 간헐적인 에러메시지 해결</li>
          <li>useRef() 로 생성된 객체 내 current 가 null 일 때를 처리해 주었음</li>
        </ul>
      </li>
      <li>POST | Signup
        <ul>
          <li>회원가입 요청 기능 구현</li>
          <li>백엔드 API 에서 Error 일 시 내려주는 유효성 검사 메시지 렌더링 구현</li>
        </ul>
      </li>
      <li>POST | Login
        <ul>
          <li>Access Token, Refresh Token 처리 (localStorage)</li>
          <li>유효성 검사 메시지 렌더링 구현</li>
        </ul>
      </li>
      <li>POST | Kakao (Social Login)
        <ul>
          <li>Rest API 를 통해 구현한 서버 코드에 맞추어 new URL(), Redirect URI 를 사용</li>
          <li>리다이렉트 시 받는 인증 코드를 서버에 요청으로 전달</li>
        </ul>
      </li>
      <li>DELETE | Logout
        <ul>
          <li>게스트의 경우 로그아웃 시 정보가 삭제</li>
          <li>일반 회원 시 AccessToken, RefreshToken 삭제</li>
        </ul>
      </li>
      <li>POST | Guest Login
        <ul>
          <li>서버로 게스트 로그인 요청 처리 </li>
        </ul>
      </li>
      <li>GET | My Information
        <ul>
          <li>로그인 시 마이 페이지에 내 정보 (닉네임, 이메일 등) 를 렌더링</li>
        </ul>
      </li>
      <li>비회원이 URI 로 /mypage 접근 시 사용을 제한하는 Modal 창 제작
        <ul>
          <li>mypage 의 뒷 배경이 어두워지면서 Modal 창 등장</li>
          <li>토큰을 발급받지 못한 비인가 사용자 이므로 Modal 창에서 회원가입으로 유도하게 하였음</li>
          <li>회원이 간혹 해당 Modal 창을 0.1초 보게 되는 순간을 토큰을 가지고 있는지 유무로 보지 못하게 하였음</li>
        </ul>
      </li>
      <li>DELETE | Unregister User
        <ul>
          <li>회원탈퇴 요청 코드 구현</li>
          <li>마이 페이지에서 ‘Delete Userinfo’ 버튼을 누를 시 모달창으로 한번 더 물어서 탈퇴 처리 진행</li>
        </ul>
      </li>
      <li>PATCH | updateUserinfo
        <ul>
          <li>회원 정보 (아바타, 닉네임, 이메일, 비밀번호) 수정 요청 코드 구현</li>
          <li>회원 정보 별로 버튼 을 통해 수정이 가능한 Modal 창에 접근 가능하도록 제작</li>
          <li>서버의 multer 연결과 관련해 formData 를 통한 사용자 아바타 이미지를 요청 및 응답 을 통해 적용</li>
        </ul>
      </li>
      <li>Scheduler 페이지 부분 기능 구현을 위한 마크업 및 CSS 작업 진행
        <ul>
          <li>스케줄을 만드는 modal 생성 및 스케줄 추가 삭제 기능 추가</li>
        </ul>
      </li>
    </ol>
  </li>
</details>

<br>
