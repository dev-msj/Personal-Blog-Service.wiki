> **나만의 블로그 글을 작성하고 관리할 수 있는 RESTful API.**<br>
> **JWT와 OAuth를 활용하여 유저를 관리한다.**

## API Spec

### Users - Auth

#### `POST /users/auth/join`

* Desc: 신규 User를 생성한다.
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;uid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;password: string<br>
}
* return: JWT

#### `POST /users/auth/login`

* Desc: uid/password로 로그인한다.
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;uid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;password: string<br>
}
* return: JWT

#### `POST /users/auth/oauth`

* Desc: Google OAuth를 통해 로그인한다.
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;authToken: string<br>
}
* return: JWT

#### `PATCH /users/auth/password`

* Desc: 비밀번호를 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;password: string<br>
}
* return: Result Message

#### `DELETE /users/auth`

* Desc: User를 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message
* note: delete cascade

<br>

### Users - Info

#### `GET /users/info`

* Desc: User의 정보를 가져온다.
* Cookie: access toekn, refresh token
* return: UserInfo

#### `GET /users/nickname/{nickname}`

* Desc: 닉네임의 중복 여부를 확인한다.
* Cookie: access toekn, refresh token
* return: Boolean

#### `POST /users/info`

* Desc: User의 정보를 생성한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;nickname: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;introduce: string,<br>
}
* return: Result Message

#### `PATCH /users/info`

* Desc: User의 정보를 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;introduce: string,<br>
}
* return: Result Message

<br><br>

### Blog - Posts

#### `GET /posts/all-users`

* Desc: 가장 최신 글부터 20개의 글과 좋아요를 누른 nickname 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: post Array

#### `GET /posts/all-users/{page}`

* Desc: page 번호에 해당하는 20개의 블로그 글을 가져온다.
* Cookie: access toekn, refresh token
* return: post Array

#### `GET /posts/users/{postUid}`

* Desc: postUid의 가장 최신 글부터 20개의 글과 좋아요를 누른 nickname 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: post Array

#### `GET /posts/users/{postUid}/{page}`

* Desc: postUid와 page 번호에 해당하는 20개의 블로그 글을 가져온다.
* Cookie: access toekn, refresh token
* return: post Array

#### `POST /posts`

* Desc: 신규 블로그 글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;subject: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /posts/{postId}`

* Desc: postId에 해당하는 글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;subject: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `DELETE /posts/{postId}`

* Desc: postId에 해당하는 글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

#### `POST /posts/likes`

* Desc: 좋아요를 누른 유저를 추가한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
}
* return: Result Message

#### `DELETE /posts/likes`

* Desc: 좋아요를 누른 유저를 삭제한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
}
* return: Result Message

<br>

### Blog - Comments

#### `GET /comments/{postUid}/{postId}`

* Desc: postId에 해당하는 댓글과 답글 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: Comment Array

#### `POST /comments`

* Desc: 신규 댓글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH comments`

* Desc: 댓글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `DELETE /comments`

* Desc: 댓글을 삭제한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
}
* return: Result Message

#### `POST /comments/likes`

* Desc: 좋아요를 누른 유저를 추가한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
}
* return: Result Message

#### `DELETE /comments/likes`

* Desc: 좋아요를 누른 유저를 삭제한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
}
* return: Result Message

<br>

### Blog - Replys

#### `POST /replys`

* Desc: 신규 답글을 등록한다. 
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;targetUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /replys`

* Desc: 답글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;replyId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `DELETE /replys/`

* Desc: 답글을 삭제한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;replyId: string,<br>
}
* return: Result Message

#### `POST /replys/likes`

* Desc: 좋아요를 누른 유저를 추가한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;replyId: string,<br>
}
* return: Result Message

#### `DELETE /replys/likes`

* Desc: 좋아요를 누른 유저를 삭제한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;postUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;postId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;commentId: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;replyId: string,<br>
}
* return: Result Message

---

* Result Message: Success || Error Message
* 모든 pk와 관련된 값은 암호화하여 송수신한다.
