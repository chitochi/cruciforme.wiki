# Authentication

## Sign up

> Sign up

```shell
http POST crucifor.me/auth/sign-up email=your@email.com password=SecurePassword
```

> Response

```json

{
    "accessToken": "...",
    "refreshToken": "..."
}
```

This endpoint allows you to create a new account. The account will be created, and you will directly receive access token and refresh token.

### Request

`POST https://crucifor.me/auth/sign-up`

#### Request fields

| Field | Description | Format |
| ----- | ----------- | ------ |
| email | The email of the new account | Text |
| password | The password of the new account | Text |

### Response

The server will respond with an access token and a refresh token.

#### Response fields

| Field | Description | Format |
| ----- | ----------- | ------ |
| accessToken | The access token | Text |
| refreshToken | The refresh token | Text |

## Sign in

> Sign in

```shell
http POST crucifor.me/auth/sign-in email=your@email.com password=SecurePassword
```

> Response

```json
{
    "accessToken": "...",
    "refreshToken": "..."
}
```

This endpoint allows you to retrieve an access token and a refresh token.

### Request

`POST https://crucifor.me/auth/sign-in`

#### Request fields

| Field | Description | Format |
| ----- | ----------- | ------ |
| email | The email of the account | Text |
| password | The password of the account | Text |

### Response

The server will respond with an access token and a refresh token.

#### Response fields

| Field | Description | Format |
| ----- | ----------- | ------ |
| accessToken | The access token | Text |
| refreshToken | The refresh token | Text |

## Refresh an acess token

> Refresh an access token

```shell
http POST crucifor.me/auth/refresh refreshToken=theRefreshToken
```

> Response

```json
{
    "accessToken": "...",
    "refreshToken": "..."
}
```

To get a new access token, you must send a refresh token to the server. You will receive a new access token and a new refresh token in response.

### Request

`POST https://crucifor.me/auth/refresh`

#### Request fields

| Field | Description | Format |
| ----- | ----------- | ------ |
| refreshToken | The refresh token | Text |

### Response

The server will respond with an access token and a refresh token.

#### Response fields

| Field | Description | Format |
| ----- | ----------- | ------ |
| accessToken | The access token | Text |
| refreshToken | The refresh token | Text |