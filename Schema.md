![image](https://github.com/dev-msj/Personal-Blog-Service/assets/43961064/97f50cdb-2bff-498b-8b79-99f66796b7cd)

### USER_AUTH

* SOCIAL_YN: 소셜 로그인 유무. Y 또는 N
* USER_ROLE: 사용자 권한. ADMIN 또는 USER

### USER_INFO

* INTRODUCE: 한 줄 소개 정도의 짧은 글

### POST

* POST_ID: auto increment
* HITS: 조회수

### POST_COMMENT

* COMMENT_ID: auto increment
* WRITER_UID: 댓글 작성자의 UID

### REPLY_COMMENT

* REPLY_ID: auto increment
* WRITER_UID: 답글 작성자의 UID
* TARGET_UID: 답글 대상의 UID