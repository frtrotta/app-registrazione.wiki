## Login
**Resource**: `/rest-api/Login`

**Method(s)**: `GET`, `POST`

**Parameter(s)**: `username`, `password`

**Returns**: The value of an authentication token. The token is also set in a cookie.

**Description**

Performs the login by username and password. It requires cookies enabled.

## Logout
**Resource**: `/rest-api/Logout`

**Method(s)**: `GET`

**Parameter(s)**: none

**Returns**: The string "ok" in case of success. An object with `code` and `message` fields in case of error. In case of success, the auth cookie is removed.

**Description**

Performs the logout.

