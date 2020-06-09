# Table of contents

- [Authentication](#Authentication)
- [Forms](#Forms)
- [Errors](#Errors)

# Authentication

## Sign up

This endpoint allows you to create a new account. The account will be created, and you will directly receive access token and refresh token.

### Example

```shell
http POST crucifor.me/auth/sign-up email=your@email.com password=SecurePassword
```

```json

{
    "accessToken": "...",
    "refreshToken": "..."
}
```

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

This endpoint allows you to retrieve an access token and a refresh token.

### Example

```shell
http POST crucifor.me/auth/sign-in email=your@email.com password=SecurePassword
```

```json
{
    "accessToken": "...",
    "refreshToken": "..."
}
```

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

To get a new access token, you must send a refresh token to the server. You will receive a new access token and a new refresh token in response.

### Example

```shell
http POST crucifor.me/auth/refresh refreshToken=theRefreshToken
```

```json
{
    "accessToken": "...",
    "refreshToken": "..."
}
```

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

# Forms

# Errors

| Error Code | Description |
| ---------- | ----------- |
| auth-bad-credentials | The password does not match the account associated with the email address, or no account is associated with the email address. |
| auth-access-token-expired | The access token has expired. You must either sign in again or use the refresh token to get a new one. |
| auth-refresh-token-expired | The refresh token has expired. You must sign in again. |
| auth-unauthorized | You do not have access to this resource. That could mean your access token is invalid. |
| bad-request | The content of the request is not correct. |
| internal | An internal error has occurred. You can try again. |
