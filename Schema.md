<img width="1482" alt="image" src="https://github.com/dev-msj/Personal-Blog-Service/assets/43961064/93820457-e230-42ea-8b18-2d53aaca1abb">

### USER_AUTH

* SOCIAL_YN: 소셜 로그인 유무. Y 또는 N
* USER_ROLE: 사용자 권한. ADMIN 또는 USER

### USER_INFO

* INTRODUCE: 한 줄 소개 정도의 짧은 글

### POST

* POST_UID: 게시물 작성자
* POST_ID: auto increment로 생성되는 게시물의 ID
* HITS: 조회수

### POST_COMMENT

* POST_UID: 게시물 작성자
* POST_ID: auto increment로 생성되는 게시물의 ID
* COMMENT_ID: auto increment로 생성되는 댓글의 ID
* WRITER_UID: 댓글 작성자의 UID

### REPLY_COMMENT

* POST_UID: 게시물 작성자
* POST_ID: auto increment로 생성되는 게시물의 ID
* COMMENT_ID: auto increment로 생성되는 댓글의 ID
* REPLY_ID: auto increment로 생성되는 답글의 ID
* WRITER_UID: 답글 작성자의 UID
* TARGET_UID: 답글 대상의 UID

### {POST 관련 테이블명}_LIKE

* UID: 좋아요를 누른 유저 ID
* 나머지 Column: 좋아요를 누른 게시물/댓글/답글의 PK