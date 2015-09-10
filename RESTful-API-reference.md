## Login
**Resource**: `/rest-api/Login`

**Method(s)**: `GET`, `POST`

**Parameter(s)**: `username`, `password`

**Returns**: The string `Ok`. An object with `code` and `message` fields in case of error. An authentication token is set as a cookie.

**Description**

Performs the login by username and password. It requires cookies.

In case of multiple request, every request provides a new authentication cookie and invalidates the previous.

## Logout
**Resource**: `/rest-api/Logout`

**Method(s)**: `GET`, `POST`

**Parameter(s)**: The auth cookie provided in the last login.

**Returns**: The string `Ok` in case of success. An object with `code` and `message` fields in case of error. In case of success, the auth cookie is removed.

**Description**

Performs the logout.

## Me
**Resource**: `/rest-api/Me`

**Method(s)**: `GET`

**Parameter(s)**: The auth cookie provided in the last login.

**Returns**: The object with the user data or `null` in case of expired or missing cookie

**Description**

The call returns the data of the current logged user.