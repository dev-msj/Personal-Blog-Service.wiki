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
* return: Success || Error Message

#### `DELETE /users`

* Desc: User를 삭제한다.
* Cookie: access toekn, refresh token
* return: Success || Error Message

### Blogs

#### `GET /blogs/{start}/{end}`

* Desc: start부터 end까지의 블로그 목록을 가져온다.
* Cookie: access toekn, refresh token
* return: Blog Array

#### `POST /blogs`

* Desc: 신규 블로그 글을 등록한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;subject: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Success || Error Message

#### `PATCH /blogs/{id}`

* Desc: 블로그 글을 수정한다.
* Cookie: access toekn, refresh token
* Body: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;subject: string,<br>
&nbsp;&nbsp;&nbsp;&nbsp;content: string,<br>
}
* return: Success || Error Message

#### `DELETE /blogs/{id}`

* Desc: 블로그 글을 삭제한다.
* Cookie: access toekn, refresh token
* return: Success || Error Message

