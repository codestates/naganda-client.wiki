### 박단비(@risha939 | Backend) <a href="https://github.com/risha939"><img src="https://img.shields.io/badge/Github-risha939-blue?style=flat&logo=github" style="height : auto; margin-left : 10px; margin-right : 10px;"></a> <a href="https://velog.io/@risha939"><img src="https://img.shields.io/badge/Blog-risha939-orange?logo=Blogger"></a>

예시) 하나 하나, 계단을 오른다 1st 프로젝트에 이어 두 번 째로 시작해본 프로젝트. 아무래도 두 번 째이다보니, 백지에서부터 프로젝트를 쌓아올린다는 막막함은 확실히 퍼스트보다 덜했습니다. 프로젝트의 규모가 더 커지고 DB의 관계도가 복잡해지면서 백엔드 입장에서도 도전적인 경험이었습니다. 하지만, 비록 프로젝트의 규모가 커지고 문제도 더욱 많아지더라도, 1st 프로젝트를 진행하며 어느 정도 감이 잡혔는지, 이번에는 난이도가 올라갔음에도 불구하고 계획한 대로 일정이 착착 진행되어 무언가 딱 들어맞는 느낌이 들었습니다. typeORM을 이용하면서 단계별로 문제에 봉착하며 해결하는데, 마치 계단을 한 계단 한 계단 차근차근 올라가며 실력이 붙는 기분이 들어 고양감을 느낄 수 있었습니다. 막히는 곳이 있더라도 차근차근, 공부를 해가며 단계별로 해결해가는 이 경험이, 앞으로의 개발 생활에서도 큰 도움이 될 것 같습니다.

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

### 이정환(@ JuicyJerry | Backend) <a href="https://github.com/JuicyJerry"><img src="https://img.shields.io/badge/Github-risha939-blue?style=flat&logo=github" style="height : auto; margin-left : 10px; margin-right : 10px;"></a> <a href="https://juicyjerry.tistory.com"><img src="https://img.shields.io/badge/Blog-JuicyJerry-orange?logo=Blogger"></a>

예시) 하나 하나, 계단을 오른다 1st 프로젝트에 이어 두 번 째로 시작해본 프로젝트. 아무래도 두 번 째이다보니, 백지에서부터 프로젝트를 쌓아올린다는 막막함은 확실히 퍼스트보다 덜했습니다. 프로젝트의 규모가 더 커지고 DB의 관계도가 복잡해지면서 백엔드 입장에서도 도전적인 경험이었습니다. 하지만, 비록 프로젝트의 규모가 커지고 문제도 더욱 많아지더라도, 1st 프로젝트를 진행하며 어느 정도 감이 잡혔는지, 이번에는 난이도가 올라갔음에도 불구하고 계획한 대로 일정이 착착 진행되어 무언가 딱 들어맞는 느낌이 들었습니다. typeORM을 이용하면서 단계별로 문제에 봉착하며 해결하는데, 마치 계단을 한 계단 한 계단 차근차근 올라가며 실력이 붙는 기분이 들어 고양감을 느낄 수 있었습니다. 막히는 곳이 있더라도 차근차근, 공부를 해가며 단계별로 해결해가는 이 경험이, 앞으로의 개발 생활에서도 큰 도움이 될 것 같습니다.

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
