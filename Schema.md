![image](https://github.com/dev-msj/Personal-Blog-Service/assets/43961064/37fe6a5b-ae05-4acc-9e15-40835bfa37ca)


### USER_AUTH

* SOCIAL_YN: 소셜 로그인 유무. Y 또는 N
* USER_ROLE: 사용자 권한. ADMIN 또는 USER

### USER_INFO

* INTRODUCE: 한 줄 소개 정도의 짧은 글

### POST

* POST_ID: auto increment로 생성되는 게시물의 ID
* POST_UID: 게시물 작성자
* HITS: 조회수

### POST_COMMENT

* POST_ID: auto increment로 생성되는 게시물의 ID
* COMMENT_ID: auto increment로 생성되는 댓글의 ID
* COMMENT_UID: 댓글 작성자의 UID

### REPLY_COMMENT

* POST_ID: auto increment로 생성되는 게시물의 ID
* COMMENT_ID: auto increment로 생성되는 댓글의 ID
* REPLY_ID: auto increment로 생성되는 답글의 ID
* REPLY_UID: 답글 작성자의 UID
* REPLY_TARGET_UID: 답글 대상의 UID

### {POST 관련 테이블명}_LIKE

* UID: 좋아요를 누른 유저 ID
* 나머지 Column: 좋아요를 누른 게시물/댓글/답글의 PK