## 회원 API Endpoints

| Method | Endpoint                                          | Description  | Access Token | Refresh Token |
|--------|---------------------------------------------------|--------------|--------------|---------------|
| POST   | [`/member/register`](#회원-가입-api)                  | 회원 가입        | N/A          | N/A           |
| GET    | [`/member/check-nickname`](#닉네임-중복-확인-api)        | 닉네임 중복 확인    | N/A          | N/A           |
| POST   | [`/member/login`](#로그인-api)                       | 로그인          | N/A          | N/A           |
| POST   | [`/member/logout`](#로그아웃-api)                     | 로그아웃         | Required     | N/A           |
| POST   | [`/member/follow/{followingId}`](#회원-팔로우-api)     | 회원 팔로우       | Required     | N/A           |
| POST   | [`/member/unfollow/{followingId}`](#회원-언팔로우-api)  | 회원 언팔로우      | Required     | N/A           |
| GET    | [`/member/me/profile`](#내-프로필-조회-api)             | 내 프로필 조회     | Required     | N/A           |
| POST   | [`/member/me/profile`](#내-프로필-수정-api)             | 내 프로필 수정     | Required     | N/A           |
| GET    | [`/member/search/{nickname}`](#회원-검색-api)         | 회원 검색        | Required     | N/A           |
| GET    | [`/member/token/refresh`](#토큰-재발급-api)            | 토큰 재발급       | N/A          | Required      |
| POST   | [`/member/email/auth/request`](#이메일-인증-코드-요청-api) | 이메일 인증 코드 요청 | N/A          | N/A           |
| POST   | [`/member/email/auth/confirm`](#이메일-인증-코드-확인-api) | 이메일 인증 코드 확인 | N/A          | N/A           |
| POST   | [`/member/email/auth/confirm`](#이메일-인증-코드-확인-api) | 이메일 인증 코드 확인 | N/A          | N/A           |
| POST   | [`/member/password/reset`](#비밀번호-초기화-api)         | 이메일 인증 코드 확인 | N/A          | N/A           |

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

## 로그아웃 API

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

## 회원 팔로우 API

- **Method**: `POST`
- **Endpoint**: `/member/follow/{followingId}`
- **Description**: 다른 사용자를 팔로우합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다."
}
```

---

## 회원 언팔로우 API

- **Method**: `POST`
- **Endpoint**: `/member/unfollow/{followingId}`
- **Description**: 다른 사용자를 언팔로우합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다."
}
```

---

## 내 프로필 조회 API

- **Method**: `GET`
- **Endpoint**: `/member/me/profile`
- **Description**: 내 프로필 정보를 조회합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "id": 1,
        "email": "admin@gmail.com",
        "nickname": "관리자",
        "phoneNumber": "010-000-0000",
        "name": "관리자",
        "profileImage": "https://our-home-recipe-bucket.s3.ap-northeast-2.amazonaws.com/no-image.jpg",
        "introduce": null
    }
}

```

---

## 내 프로필 수정 API

- **Method**: `POST`
- **Endpoint**: `/member/me/profile`
- **Description**: 내 프로필 정보를 수정합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Request Body

- **Content-Type**: `multipart/form-data`

##### Fields:

1. **member** (JSON, optional)
    - 프로필 정보를 담은 JSON 객체
    - ```json
        {
          "nickname": "변경할 닉네임",
          "introduce": "변경할 소개"
        }
      ```

2. **profileImage** (file, optional)
    - 업로드할 프로필 이미지 파일
    - JPEG 또는 PNG 파일

#### Response

```json
{
    "code": 200,
    "message": "프로필 수정이 정상적으로 처리되었습니다.",
    "data": {
        "id": 1
    }
}

```

---

## 회원 검색 API

- **Method**: `GET`
- **Endpoint**: `/member/search/{nickname}?page=0` -> PathVariable: nickname, RequestParam: page
- **Description**: 닉네임으로 회원을 검색합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "totalPages": 1,
        "totalElements": 2,
        "size": 10,
        "content": [
            {
                "id": 2,
                "nickname": "회원 닉네임"
            },
            {
                "id": 3,
                "nickname": "회원 닉네임2"
            }
        ],
        "number": 0,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "pageable": {
            "pageNumber": 0,
            "pageSize": 10,
            "sort": {
                "empty": true,
                "sorted": false,
                "unsorted": true
            },
            "offset": 0,
            "paged": true,
            "unpaged": false
        },
        "numberOfElements": 2,
        "first": true,
        "last": true,
        "empty": false
    }
}

```

---

## 토큰 재발급 API

- **Method**: `GET`
- **Endpoint**: `/member/token/refresh`
- **Description**: 액세스 토큰, 리프래시 토큰을 재발급받습니다.
- **Headers["Authorization"]**: Bearer {JWT_REFRESH_TOKEN}

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "accessToken": "NEW_JWT_ACCESS_TOKEN",
        "refreshToken": "NEW_JWT_REFRESH_TOKEN"
    }
}

```

---

## 이메일 인증 코드 요청 API

- **Method**: `POST`
- **Endpoint**: `/member/email/auth/request`
- **Description**: 이메일 인증 코드를 요청합니다.

#### Request Body

- **Content-type**: application/json

```json
{
    "email": "admin@gmail.com"
}
```

#### Response

```json
{
    "code": 200,
    "message": "인증 메일이 정상적으로 발송되었습니다."
}

```

---

## 이메일 인증 코드 확인 API

- **Method**: `POST`
- **Endpoint**: `/member/email/auth/confirm`
- **Description**: 이메일 인증 코드를 확인합니다.

#### Request Body

- **Content-type**: application/json

```json
{
    "email": "admin@gmail.com",
    "authCode": "이메일에 발급된 인증 코드"
}
```

#### Response

```json
{
    "code": 200,
    "message": "이메일 인증이 정상적으로 처리되었습니다."
}
```

---

## 비밀번호 초기화 API

- **Method**: `POST`
- **Endpoint**: `/member/password/reset`
- **Description**: 새로운 비밀번호 발급 후 이메일로 전송합니다.

#### Request Body

- **Content-type**: application/json

```json
{
    "email": "admin@gmail.com",
    "name": "관리자",
    "phoneNumber": "010-1234-5678"
}
```

#### Response

```json
{
   "code": 200,
   "message": "비밀번호 초기화 메일이 정상적으로 발송되었습니다."
}
```

---