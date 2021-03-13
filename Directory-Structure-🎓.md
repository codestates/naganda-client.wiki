![Directory](https://user-images.githubusercontent.com/54801463/110907547-e951b300-8350-11eb-95fa-e7ad4deb5ce7.png)

### Frontend
- src : 예시) 리액트의 컴포넌트들을 관리하기 위한 폴더
  - **_actions** : 사용자, 혹은 카드 와 관련된 특정 액션 (회원가입, 추가 등) 을 정의한 함수를 관리하는 디렉토리
  - **_reducers** : 각 액션 타입에 따라 switch 와 case 구문으로 상태를 관리하는 디렉토리
  - **assets** : 서비스를 만드는데 필요한 CSS 구조와 image 파일들을 모아둔 디렉토리
    - **images** : 로고나 기본 이미지, gif, svg 파일 등을 모아둔 디렉토리
    - **scss** : CSS 마크업 구조가 모두 모아져 있는 디렉토리, main.scss 와 index.js 가 연결됨.
  - **components** :  Pages 내에 있는 컴포넌트를 구성하기 위한 부분적인 component 들이 모여 있는 디렉토리
    - **Headers** : 회원 유무에 따라 버튼 및 요청을 달리 처리하기 위해 3가지 헤더로 구성됨
    - **mock** : 백엔드의 데이터를 실제로 받아 올 수 있는지 먼저 테스트 하기 위한 목업데이터가 있는 디렉토리
    - **PopupModify** : 
    - **PopupWithdrawal** : 
    - **SchedulePage** : 
      - **ScCards** : 
  - **pages** : 
  - **utils** : 

### Backend
- **router** : 클라이언트의 요청에 맞게 데이터베이스와 버킷을 관리하기 위한 로직이 담겨 있는 폴더
- **models** : 데이터가 들어가기 전에 체계적으로 들어갈 수 있게 하기 위해 짜여진 컬렉션 모델링 파일을 관리하기 위한 폴더
- **controllers** : 페이지별로 API를 관리하기 위한 폴더
  - **login** : 로그인페이지에서 사용되는 API를 관리하기 위한 폴더
  - **main** : 랜딩페이지와 회원가입페이지에서 사용되는 API를 관리하기 위한 폴더
  - **mypage** : 마이페이지에서 사용되는 API를 관리하기 위한 폴더
  - **schedule** : 스케줄을 관리하는데 사용 되어지는 API를 관리하기 위한 폴더