<br>

# Login

<details>
<summary><strong>Login</strong> <img src="https://img.shields.io/badge/POST-brightgreen?style=flat"></summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary><strong>Social Login (kakao)</strong> <img src="https://img.shields.io/badge/POST-brightgreen?style=flat"></summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary><strong>Guest Login</strong> <img src="https://img.shields.io/badge/POST-brightgreen?style=flat"></summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>


`/users/login`
* Request : email, password
* Response : accessToken, refreshToken(Header), message
<img width=550 src="https://lh3.googleusercontent.com/HxBjfYLHHTWipXW4ZiscTZZ473ZTSi-O6WtY8DTqyQz3s45p8ddPevOzr-ULwXlXo56sFabcdXglHekySjCqDJmCAOdZI1AHPmJyM_H9WuiBa7LkL360OJ-B_Nf8W_wjLabymYKrUHk">

### Social Login (kakao) <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/users/kakao`
* Request : authorizationCode
* Response : accessToken, message

### Guest Login <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/users/guest`
* Request : .
* Response :accessToken, refreshToken(Header), message
<br>

***

# Mypage

<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
### Logout <img src="https://img.shields.io/badge/DELETE-red?style=flat">
`/users/logout`
* Request : Authorization(Header)
* Response : email, message

### My Information <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/users/myinfo`
* Request : Authorization(Header)
* Response : avatar, nickname, email

### My Schedule Information <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/users/schedules`
* Request : Authorization(Header)
* Response : myScheduleList

### Modify My Information <img src="https://img.shields.io/badge/PATCH-5CD1E5?style=flat">
`/users/updateUserInfo`
* Request: Authorization (Header), avatar(File), nickname, email, password
* Response : message

### Unregister User <img src="https://img.shields.io/badge/DELETE-red?style=flat">
`/users/delete`
* Request: Authorization (Header)
* Response : message

### Remove My Schedule <img src="https://img.shields.io/badge/DELETE-red?style=flat">
`/users/removeSchedules/:scheduleid`
* Request: sheduleid (Path Parameter), Authorization (Header)
* Response : message
<br>

***

# Mainpage

<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
### Signup <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/users/signup`
* Request: nickname, email, password
* Response : id, nickname, email, message

### Main Like <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/main/top4`
* Request: .
* Response : top4List

### Search <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/main/search`
* Request: hashtag
* Response : searchResultList
<br>

***

# Schedule

<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
<details>
<summary>바밤바</summary>
<ul>
<li><a href="https://github.com/psh0121"><img src="https://img.shields.io/badge/Github-psh0121-blue?style=plastic&logo=Github"></a></li>
  <li>Position: Back-End</li>
  <li>Stack: .</li>
  <li>
<span>Contributions</span>
    <ul>
      <li>
        <strong>sample</strong>
      </li>
</details>
### Save <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/schedule/save`
* Request: Authorization (Header), thumbnail, scheduleTitle, hashtag, scheduleTitle, detail, time, place
* Response : id

### Modify <img src="https://img.shields.io/badge/PUT-orange?style=flat">
`/schedule/modify/:scheduleId`
* Request: scheduleId (Path Parameter), Authorization (Header), thumbnail, scheduleTitle, hashtag, detailTitle, comment, time, place (추후에 변경될 가능성 있음)
* Response : id

### Best And Worst <img src="https://img.shields.io/badge/PATCH-5CD1E5?style=flat">
`/schedule/bestworst/:scheduleId`
* Request: scheduleId (Path Parameter), Authorization (Header), best, worst
* Response : message

### Book Mark <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/schedule/bookmark/:scheduleId`
* Request: scheduleId (Path Parameter), Authorization (Header), bookmark
* Response : message

### One Schedule Information <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/schedule/:scheduleId`
* Request : scheduleId (Path Parameter)
* Response : schedule information

<br>
