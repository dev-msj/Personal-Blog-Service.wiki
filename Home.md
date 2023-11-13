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

### Blogs

#### `GET /blogs`

* Desc: 가장 최신 글부터 20개의 블로그 글을 가져온다.
* Cookie: access toekn, refresh token
* return: Blog Array

#### `GET /blogs/{blogId}`

* Desc: blogId에 해당하는 글부터 20개의 블로그 글을 가져온다.
* Cookie: access toekn, refresh token
* return: Blog Array

#### `POST /blogs`

* Desc: 신규 블로그 글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;subject: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /blogs/{blogId}`

* Desc: blogId에 해당하는 글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;subject: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `DELETE /blogs/{blogId}`

* Desc: blogId에 해당하는 글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

#### `GET /blogs/{blogId}/comments`

* Desc: blogId에 해당하는 댓글 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: Comment Array

#### `POST /blogs/{blogId}/comments`

* Desc: blogId에 신규 댓글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /blogs/{blogId}/comments/{commentId}`

* Desc: commentId에 해당하는 댓글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /blogs/{blogId}/comments/{commentId}`

* Desc: commentId에 해당하는 댓글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

#### `GET /blogs/{blogId}/replys`

* Desc: blogId에 해당하는 답글 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: Reply Array

#### `POST /blogs/{blogId}/comments`

* Desc: blogId에 신규 댓글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /blogs/{blogId}/comments/{commentId}`

* Desc: commentId에 해당하는 댓글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Result Message

#### `PATCH /blogs/{blogId}/comments/{commentId}`

* Desc: commentId에 해당하는 댓글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Result Message

---

* Result Message: Success || Error Message
