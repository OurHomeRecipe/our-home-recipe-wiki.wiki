## 레시피 API Endpoints

| Method | Endpoint                                        | Description    | Access Token |
|--------|-------------------------------------------------|----------------|--------------|
| GET    | [`/recipe/metadata`](#레시피-메타데이터-조회-api)         | 레시피 메타데이터 조회   | N/A          |
| POST   | [`/recipe/register`](#레시피-등록-api)               | 레시피 등록         | Required     |
| GET    | [`/recipe/search`](#레시피-이름-조회-api)              | 레시피 이름 조회      | N/A          |
| GET    | [`/recipe/member/search`](#레시피-회원-닉네임-조회-api)   | 레시피 회원 닉네임 조회  | N/A          |
| GET    | [`/recipe/guest/{recipeId}`](#레시피-상세-조회게스트-api) | 레시피 상세 조회(게스트) | N/A          |
| GET    | [`/me`](#나의-레시피-조회-api)                         | 나의 레시피 조회      | Required     |
| POST   | [`/recipe/review`](#레시피-리뷰-등록-api)              | 레시피 리뷰 등록      | Required     |
| GET    | [`/recipe/review`](#레시피-리뷰-조회-api)              | 레시피 리뷰 조회      | N/A          |

---

## 레시피 메타데이터 조회 API

- **Method**: `GET`
- **Endpoint**: `/recipe/metadata`
- **Description**: 레시피 메타데이터를 조회합니다.

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "ingredients": [
            {
                "ingredientId": 1,
                "ingredientName": "대파",
                "ingredientUnit": "ea"
            },
            {
                "ingredientId": 2,
                "ingredientName": "청양고추",
                "ingredientUnit": "ea"
            },
            {
                "ingredientId": 3,
                "ingredientName": "쌀뜨물",
                "ingredientUnit": "ml"
            }
        ],
        "tags": [
            {
                "tagTypeName": "식사 시간",
                "tags": [
                    {
                        "tagId": 1,
                        "tagName": "아침"
                    },
                    {
                        "tagId": 2,
                        "tagName": "점심"
                    },
                    {
                        "tagId": 3,
                        "tagName": "저녁"
                    }
                ]
            },
            {
                "tagTypeName": "계절",
                "tags": [
                    {
                        "tagId": 8,
                        "tagName": "봄"
                    },
                    {
                        "tagId": 9,
                        "tagName": "여름"
                    },
                    {
                        "tagId": 10,
                        "tagName": "가을"
                    },
                    {
                        "tagId": 11,
                        "tagName": "겨울"
                    }
                ]
            },
            {
                "tagTypeName": "인분",
                "tags": [
                    {
                        "tagId": 12,
                        "tagName": "1인분"
                    },
                    {
                        "tagId": 13,
                        "tagName": "2인분"
                    },
                    {
                        "tagId": 14,
                        "tagName": "3인분"
                    },
                    {
                        "tagId": 15,
                        "tagName": "4인분"
                    },
                    {
                        "tagId": 16,
                        "tagName": "가족"
                    }
                ]
            },
            {
                "tagTypeName": "목적",
                "tags": [
                    {
                        "tagId": 4,
                        "tagName": "일상"
                    },
                    {
                        "tagId": 5,
                        "tagName": "파티"
                    },
                    {
                        "tagId": 6,
                        "tagName": "다이어트"
                    },
                    {
                        "tagId": 7,
                        "tagName": "손님"
                    }
                ]
            }
        ]
    }
}
```

---

## 레시피 등록 API

- **Method**: `POST`
- **Endpoint**: `/recipe/register`
- **Description**: 레시피 등록합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Request Body

- **Content-Type**: `multipart/form-data`

##### Fields:

1. **recipe** (JSON, optional)
    - 프로필 정보를 담은 JSON 객체
    - ```json
        {
            "recipeName": "레시피 테스트",
            "description": "레시피 테스트 설명",
            "tags": [
                        {
                            "tagId": 12,
                            "tagName": "1인분",
                            "tagTypeName": "인분"
                        }
                    ],
            "ingredients": [
                        {
                            "ingredientId": 5,
                            "ingredientName": "돼지고기",
                            "ingredientQuantity": "100"
                        }
                    ]
        }
        ```

2. **recipeImage** (file, optional)
    - 업로드할 프로필 이미지 파일
    - JPEG 또는 PNG 파일

#### Response

```json
{
    "code": 201,
    "message": "정상적으로 생성되었습니다.",
    "data": {
        "id": 3
    }
}

```

---

## 레시피 이름 조회 API

- **Method**: `GET`
- **Endpoint**: `/recipe/search?name=돼지&page=0` -> RequestParam: name(option 생략시 전체 조회), page
- **Description**: 레시피 이름으로 레시피를 조회합니다.

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "totalPages": 1,
        "totalElements": 2,
        "size": 9,
        "content": [
            {
                "recipeId": 1,
                "recipeName": "돼지고기",
                "rating": 0.0,
                "viewCount": 1,
                "createdBy": "관리자 닉네임"
            },
            {
                "recipeId": 2,
                "recipeName": "돼지고기 테스트",
                "rating": 0.0,
                "viewCount": 10,
                "createdBy": "관리자 닉네임"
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
            "pageSize": 9,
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

## 레시피 회원 닉네임 조회 API

- **Method**: `GET`
- **Endpoint**: `/recipe/member/search?nickname=관리자 닉네임&page=0` -> RequestParam: nickname(option 생략시 전체 조회), page
- **Description**: 레시피를 올린 회원의 닉네임을 조회합니다.

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "totalPages": 1,
        "totalElements": 2,
        "size": 9,
        "content": [
            {
                "recipeId": 1,
                "recipeName": "돼지고기",
                "rating": 0.0,
                "viewCount": 1,
                "createdBy": "관리자 닉네임"
            },
            {
                "recipeId": 2,
                "recipeName": "돼지고기 테스트",
                "rating": 0.0,
                "viewCount": 10,
                "createdBy": "관리자 닉네임"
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
            "pageSize": 9,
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

## 레시피 상세 조회(게스트) API

- **Method**: `GET`
- **Endpoint**: `/recipe/guest/{recipeId}` -> PathVariable: recipeId
- **Description**: 게스트 사용자가 레시피 상세 정보를 조회합니다.

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "recipeId": 1,
        "recipeName": "돼지고기",
        "recipeImage": "https://our-home-recipe-bucket.s3.ap-northeast-2.amazonaws.com/no-image.jpg",
        "tags": [
            {
                "tagTypeName": "식사 시간",
                "tags": [
                    {
                        "tagId": 1,
                        "tagName": "아침"
                    }
                ]
            }
        ],
        "ingredients": [
            {
                "ingredientId": 1,
                "ingredientName": "대파",
                "ingredientQuantity": 2.00,
                "ingredientUnit": "ea"
            },
            {
                "ingredientId": 5,
                "ingredientName": "돼지고기",
                "ingredientQuantity": 100.00,
                "ingredientUnit": "g"
            }
        ],
        "member": {
            "memberId": 1,
            "memberNickname": "관리자 닉네임",
            "memberProfileImage": "https://our-home-recipe-bucket.s3.ap-northeast-2.amazonaws.com/no-image.jpg"
        }
    }
}

```

---

## 나의 레시피 조회 API

- **Method**: `GET`
- **Endpoint**: `/me?page=0` -> RequestParam: page
- **Description**: 내가 등록한 레시피를 조회합니다.
-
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
                "recipeId": 1,
                "recipeName": "돼지고기",
                "recipeImage": "https://our-home-recipe-bucket.s3.ap-northeast-2.amazonaws.com/no-image.jpg",
                "rating": 0.0,
                "viewCount": 0,
                "createdBy": "관리자 닉네임"
            },
            {
                "recipeId": 2,
                "recipeName": "돼지고기 테스트",
                "recipeImage": "https://our-home-recipe-bucket.s3.ap-northeast-2.amazonaws.com/no-image.jpg",
                "rating": 0.0,
                "viewCount": 10,
                "createdBy": "관리자 닉네임"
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
        "first": true,
        "last": true,
        "numberOfElements": 2,
        "empty": false
    }
}

```

---

## 레시피 리뷰 등록 API

- **Method**: `POST`
- **Endpoint**: `/recipe/review`
- **Description**: 레시피 리뷰를 등록합니다.
- **Headers["Authorization"]**: Bearer {JWT_ACCESS_TOKEN}

#### Request Body

- **Content-Type**: `application/json`

```json
{
    "recipeId": 1,
    "content": "레시피 리뷰 등록1",
    "rating": "0.5"
}
```

#### Response

```json
{
    "code": 201,
    "message": "정상적으로 생성되었습니다.",
    "data": {
        "review_id": 2
    }
}
```

---

## 레시피 리뷰 조회 API

- **Method**: `GET`
- **Endpoint**: `/recipe/review?recipeId=1&page=0` -> RequestParam: recipeId, page
- **Description**: 레시피 리뷰를 조회합니다.

#### Response

```json
{
    "code": 200,
    "message": "정상적으로 처리되었습니다.",
    "data": {
        "totalPages": 1,
        "totalElements": 2,
        "first": true,
        "last": true,
        "size": 9,
        "content": [
            {
                "reviewId": 1,
                "content": "레시피 리뷰 등록",
                "rating": 1.5,
                "createdBy": "성오",
                "createdAt": "2024-10-15T16:48:36",
                "updatedAt": "2024-10-15T16:48:36"
            },
            {
                "reviewId": 2,
                "content": "레시피 리뷰 등록1",
                "rating": 0.5,
                "createdBy": "성오",
                "createdAt": "2024-10-15T16:51:02",
                "updatedAt": "2024-10-15T16:51:02"
            }
        ],
        "number": 0,
        "sort": {
            "empty": true,
            "unsorted": true,
            "sorted": false
        },
        "pageable": {
            "pageNumber": 0,
            "pageSize": 9,
            "sort": {
                "empty": true,
                "unsorted": true,
                "sorted": false
            },
            "offset": 0,
            "unpaged": false,
            "paged": true
        },
        "numberOfElements": 2,
        "empty": false
    }
}
```

---