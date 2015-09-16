## Introduction
HTTP requests con use either JSON or NVP (Name Value Pair) for both the query string and the body.

Regardind the body, the currently supported content types are:
- `application/json`
- `application/json;charset=UTF-8`
- `application/x-www-form-urlencoded`
- `multipart/form-data`

## Date and time format
Date must be either in the format `yyyy/MM/dd` or `yyyy-MM-dd` (according to the format definition of the `date` filter of AngulaJS).

The time must be in the format `HH:mm:ss`.

The date and time must be either in the format `yyyy/MM/dd HH:mm:ss` or `yyyy-MM-dd HH:mm:ss`.

## Authentication

### Login
**Resource**: `/rest-api/Login`

**Method(s)**: `GET`, `POST`

**Parameter(s)**: `email`, `password`

**Returns**: The string `Ok`. An object with `code` and `message` fields in case of error. An authentication token is set as a cookie.

**Description**

Performs the login by username and password. It requires cookies.

In case of multiple request, every request provides a new authentication cookie and invalidates the previous.

### Logout
**Resource**: `/rest-api/Logout`

**Method(s)**: `GET`, `POST`

**Parameter(s)**: The auth cookie provided in the last login.

**Returns**: The string `Ok` in case of success. An object with `code` and `message` fields in case of error. In case of success, the auth cookie is removed.

**Description**

Performs the logout.

### Me
**Resource**: `/rest-api/Me`

**Method(s)**: `GET`

**Parameter(s)**: The auth cookie provided in the last login.

**Returns**: The object with the user data or `null` in case of expired or missing cookie

**Description**

The call returns the data of the current logged user.

## Resources
### Querying the collections
Any read operation can define parameters for filtering, sorting and limiting the number of results.

The API adheres to the [Deployd standard](http://docs.deployd.com/docs/collections/reference/querying-collections.html).

### Gara
**Resource**: `/rest-api/Gara[/<id>]`

**Method(s)**: `GET`

**Parameter(s)**: Filter parameters according to [Querying the collections](#querying-the-collections). No authentication is required.

**Returns**: An array of objects, with child objects. By default the number of objects is limited to 50.
The `Abilitazione...` child objects are ordered by `id` (of the inner element) and by `finoAl` ascendent. To get the current elements, one can iterate the group and take the first that has `finoAl` greater than current datetime, for each different `id`.

### TesseratiFitri
**Resource**: `/rest-api/TesseratiFitri[/<tessera>]`

**Method(s)**: `GET`

**Parameter(s)**: Filter parameters according to [Querying the collections](#querying-the-collections). No authentication is required.

**Returns**: An array of objects, with child objects. By default the number of objects is limited to 50.

### Utente
**Resource**: `/rest-api/Utente[/<id>]`

**Method(s)**:
- `GET`: read. Everybody can read, therefore usecure fields (e.g. password) are removed.
- `POST`, `PUT`: update (in case of `id` provided) or creation. Only Amministratore can update and only Amministratore can create a user that is Amministratore. Please consider that `gettoneAutenticazione` and `gettoneAutenticazioneScadeIl` cannot be influenced during update and creation.  

**Parameter(s)**: Filter parameters according to [Querying the collections](#querying-the-collections).

**Returns**: An array of objects, with child objects. By default the number of objects is limited to 50.