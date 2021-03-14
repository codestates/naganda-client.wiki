![Directory](https://user-images.githubusercontent.com/54801463/110907547-e951b300-8350-11eb-95fa-e7ad4deb5ce7.png)

### Frontend
- **src** : 리액트의 컴포넌트들을 관리하기 위한 폴더
  - **_actions** : 사용자, 혹은 카드 와 관련된 특정 액션 (회원가입, 추가 등) 을 정의한 함수를 관리하는 폴더
  - **_reducers** : 각 액션 타입에 따라 switch 와 case 구문으로 상태를 관리하는 폴더
  - **assets** : 서비스를 만드는데 필요한 CSS 구조와 image 파일들을 모아둔 폴더
    - **images** : 로고나 기본 이미지, gif, svg 파일 등을 모아둔 폴더
    - **scss** : CSS 마크업 구조가 모두 모아져 있는 디렉토리, main.scss 와 index.js 가 연결됨
  - **components** :  Pages 내에 있는 컴포넌트를 구성하기 위한 부분적인 component 들이 모여 있는 폴더
    - **Headers** : 회원 유무에 따라 버튼 및 요청을 달리 처리하기 위해 3가지 헤더로 구성됨
    - **mock** : 백엔드의 데이터를 실제로 받아 올 수 있는지 먼저 테스트 하기 위한 목업 데이터가 있는 폴더
    - **PopupModify** : 마이페이지에서 회원정보를 수정하기 위한 버튼을 누를 시 나타나는 Modal 창을 띄우게 하는 폴더
    - **PopupWithdrawal** : Delete 버튼을 누를 시 회원 탈퇴 유무를 재확인하는 모달창 및 탈퇴 기능 구현을 하는 폴더
    - **SchedulePage** : 스케줄러 메인과 헤시태그가 있는 컴포넌트로 구성되어 있으며, SchedulerBoard 를 부모로 하여 아침, 오후, 심야 등으로 이어지는 ScColumn 컴포넌트가 담겨 있는 폴더
      - **ScCards** : ScColumn 의 자식 요소, 카드 하나를 뜻하는 ScCard.js 와 카드 하나를 추가하는 AddCard.js 컴포넌트로 구성된 폴더
  - **pages** : 실제 URL 라우팅이 연결되어 있으며 App 에서 바로 이어지는 실제 페이지 하나 하나를 의미하는 컴포넌트가 담긴 폴더
  - **utils** : 매번 서버에 요청 시마다 axios 를 쓰는 것을 편리하게 하기 위해 axios 요청을 모듈화 해놓은 axios.js 파일이 담긴 디렉토리

### Backend
- **router** : 클라이언트의 요청에 맞게 데이터베이스와 버킷을 관리하기 위한 로직이 담겨 있는 폴더
- **models** : 데이터가 들어가기 전에 체계적으로 들어갈 수 있게 하기 위해 짜여진 컬렉션 모델링 파일을 관리하기 위한 폴더
- **controllers** : 페이지별로 API를 관리하기 위한 폴더
  - **login** : 로그인페이지에서 사용되는 API를 관리하기 위한 폴더
  - **main** : 랜딩페이지와 회원가입페이지에서 사용되는 API를 관리하기 위한 폴더
  - **mypage** : 마이페이지에서 사용되는 API를 관리하기 위한 폴더
  - **schedule** : 스케줄을 관리하는데 사용 되어지는 API를 관리하기 위한 폴더