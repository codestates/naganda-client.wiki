### API document link: 
https://zoomin-center.gitbook.io/naganda/
<br><br>

# Login

### Login <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/users/login`
* Request : email, password
* Response : token, message

### Social Login (kakao) <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/kakao/login`
* Request : Authorization code
* Response : accessToken

### Guest Login <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/guests/login`
* Request : .
* Response : token
<br>

***

# Mypage

### Logout <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/users/logout/:nickname`
* Request : nickname(Path Parameter), Authorization(Header)
* Response : token(null), message

### My Information <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/users/:nickname`
* Request : nickname (Path Parameter), Authorization(Header)
* Response : avatar, nickname, email

### My Schedule Information <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/users/schedules/:nickname`
* Request : nickname (Path Parameter), Authorization(Header)
* Response : myScheduleList

### Modify My Information <img src="https://img.shields.io/badge/PATCH-5CD1E5?style=flat">
`/users/updateUserInfo/:nickname`
* Request: nickname (Path Parameter), Authorization (Header), avatar, nickname, email, password
* Response : message

### Unregister User <img src="https://img.shields.io/badge/DELETE-red?style=flat">
`/users/delete/:nickname`
* Request: nickname (Path Parameter), Authorization (Header)
* Response : message

### Remove My Schedule <img src="https://img.shields.io/badge/DELETE-red?style=flat">
`/users/removeSchedules/:id`
* Request: id (Path Parameter), Authorization (Header)
* Response : message
<br>

***

# Mainpage

### Signup <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/users/signup`
* Request: nickname, email, password
* Response : id, nickname, email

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

### Save <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/schedule/save`
* Request: Authorization (Header), thumbnail, scheduleTitle, hashtag, detailTitle, comment, time, place (추후에 변경될 가능성 있음)
* Response : id

### Modify <img src="https://img.shields.io/badge/PATCH-5CD1E5?style=flat">
`/schedule/modify/:scheduleId`
* Request: scheduleId (Path Parameter), Authorization (Header), thumbnail, scheduleTitle, hashtag, detailTitle, comment, time, place (추후에 변경될 가능성 있음)
* Response : id

### Best And Worst <img src="https://img.shields.io/badge/PATCH-5CD1E5?style=flat">
`/schedule/bestworst/:scheduleId`
* Request: scheduleId (Path Parameter), Authorization (Header), best, worst
* Response : best, worst

### like <img src="https://img.shields.io/badge/POST-brightgreen?style=flat">
`/schedule/like/:scheduleId`
* Request: scheduleId (Path Parameter), Authorization (Header), like
* Response : message

### One Schedule Information <img src="https://img.shields.io/badge/GET-blue?style=flat">
`/schedules/:scheduleId`
* Request : scheduleId (Path Parameter)
* Response : schedule information

<br>
