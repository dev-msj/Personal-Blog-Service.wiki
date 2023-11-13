> **나만의 블로그 글을 작성하고 관리할 수 있는 RESTful API.**<br>
> **JWT와 OAuth를 활용하여 유저를 관리한다.**

## API Spec

### Users

#### `GET /users`

* Desc: User의 정보를 가져온다.
* Cookie: access toekn, refresh token
* return: UserInfo

#### `POST /users/join`

* Desc: 신규 User를 생성한다.
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;uid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;name: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;password: string<br>
}
* return: Success || Error Message

#### `POST /users/login`

* Desc: uid/password로 로그인한다.
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;uid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;password: string<br>
}
* return: Success || Error Message

#### `POST /users/oauth`

* Desc: Google OAuth를 통해 로그인한다.
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;authToken: string<br>
}
* return: Success || Error Message

#### `PATCH /users`

* Desc: 신규 User를 생성한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;uid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;name: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;password: string<br>
}
* return: Result Message

#### `DELETE /users`

* Desc: User를 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

<br><br>

### Blog - Post

#### `GET /posts`

* Desc: 가장 최신 글부터 20개의 블로그 글을 가져온다.
* Cookie: access toekn, refresh token
* return: post Array

#### `GET /posts/{postId}`

* Desc: postId에 해당하는 글부터 20개의 블로그 글을 가져온다.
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

### Blog - Comment

#### `GET /posts/{postId}/comments`

* Desc: postId에 해당하는 댓글 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: Comment Array

#### `POST /posts/{postId}/comments`

* Desc: postId에 신규 댓글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /posts/{postId}/comments/{commentId}`

* Desc: commentId에 해당하는 댓글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `DELETE /posts/{postId}/comments/{commentId}`

* Desc: commentId에 해당하는 댓글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

### Blog - Reply

#### `GET /posts/{postId}/replys`

* Desc: postId에 해당하는 답글 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: Reply Array

#### `POST /posts/{postId}/comments/{commentId}/replys/`

* Desc: postId의 commentId에 신규 답글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;targetUid: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /posts/{postId}/comments/{commentId}/replys/{replyId}`

* Desc: replyId에 해당하는 댓글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `DELETE /posts/{postId}/comments/{commentId}/replys/{replyId}`

* Desc: replyId에 해당하는 댓글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

---

* Result Message: Success || Error Message
