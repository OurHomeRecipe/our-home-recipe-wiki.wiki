## 회원 API Endpoints

| Method | Endpoint                                          | Description  | Access Token | Refresh Token |
|--------|---------------------------------------------------|--------------|--------------|---------------|
| POST   | [`/member/register`](#회원-가입-api)                  | 회원 가입        | N/A          | N/A           |
| GET    | [`/member/check-nickname`](#닉네임-중복-확인-api)        | 닉네임 중복 확인    | N/A          | N/A           |
| POST   | [`/member/login`](#로그인-api)                       | 로그인          | N/A          | N/A           |
| POST   | [`/member/logout`](#로그아웃-api)                     | 로그아웃         | Required     | N/A           |
| POST   | [`/member/follow/{followingId}`](#회원-팔로우-api)     | 회원 팔로우       | Required     | N/A           |
| GET    | [`/member/me/profile`](#내-프로필-조회-api)             | 내 프로필 조회     | Required     | N/A           |
| POST   | [`/member/me/profile`](#내-프로필-수정-api)             | 내 프로필 수정     | Required     | N/A           |
| GET    | [`/member/search/{nickname}`](#회원-검색-api)         | 회원 검색        | Required     | N/A           |
| GET    | [`/member/token/refresh`](#토큰-재발급-api)            | 토큰 재발급       | N/A          | Required      |
| POST   | [`/member/email/auth/request`](#이메일-인증-코드-요청-api) | 이메일 인증 코드 요청 | N/A          | N/A           |
| POST   | [`/member/email/auth/confirm`](#이메일-인증-코드-확인-api) | 이메일 인증 코드 확인 | N/A          | N/A           |
| POST   | [`/member/unfollow/{followingId}`](#회원-언팔로우-api)  | 회원 언팔로우      | Required     | N/A           |

---

## 회원 가입 API

- **Method**: `POST`
- **Endpoint**: `/member/register`
- **Description**: 새로운 사용자를 등록합니다.

#### Request Body
- **Content-Type**: `application/json`
```json
{
    "email": "test@example.com",
    "password": "Pass123!@",
    "passwordConfirm": "Pass123!@",
    "nickname": "testUser",
    "phoneNumber": "010-1234-5678",
    "name": "테스트",
    "introduce": ""
}
```

#### Response

```json
{
    "code": 201,
    "message": "정상적으로 생성되었습니다.",
    "data": {
        "id": 4
    }
}
```

---

## 닉네임 중복 확인 API

- **Method**: `GET`
- **Endpoint**: `/member/check-nickname`
- **RequestParam**: `{nickname}`
- **Content-Type**: `application/json`
- **Description**: 사용자의 닉네임 중복 여부를 확인합니다.

#### Response

```json
{
    "code": 200,
    "message": "사용 가능한 닉네임입니다."
}
```

---

## 로그인 API

- **Method**: `POST`
- **Endpoint**: `/member/login`
- **Description**: 사용자가 로그인합니다.

#### Request Body
- **Content-Type**: `application/json`
```json
{
    "email": "admin@gmail.com",
    "password": "Admin1234!@"
}
```

#### Response

```json
{
  "code": 200,
  "message": "정상적으로 처리되었습니다.",
  "data": {
    "accessToken": "JWT_ACCESS_TOKEN",
    "refreshToken": "JWT_REFRESH_TOKEN"
  }
}
```
---

## 로그인 API

- **Method**: `POST`
- **Endpoint**: `/member/logout`
- **Description**: 사용자가 로그아웃합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 로그아웃 처리되었습니다."
}
```
---