## Routes

### `/auth`

#### POST `/login/lti`

This route should be called by Stud.IP. It accepts the LTI data, verifies it and redirects to the URL specified in the settings file.

***Input***
```
LTI data
```

***Output***
```
Redirect to <auth.lti.redirect@Settings.toml>#<session token>
```

***Errors***

- 400: Wrong input data
- 401: LTI validation failed
- 403: LTI is disabled for this user

#### POST `/login/password`

Password login.

***Input***
```
{
  "username": <String>,
  "password": <String>,
  "course": <String>
}
```

***Output***
```
{
  "token": <String>
}
```

***Errors***

- 400: Wrong input data
- 401: Wrong password
- 403: No password set for this user
- 404: Non-existing user or course

#### POST `/login/debug/<username>/<course>`

Debug login. Requires `auth.debug_route_enabled = true` and header `Authorization: Bearer <auth.debug_key@Settings.toml>`.

***Input***
```
-
```

***Output***
```
<Session token as string>
```

***Errors***

- 400: Wrong header format
- 401: Wrong debug key
- 403: `auth.debug_route_enabled = false`
- 404: Non-existing user or course

#### DELETE `/logout/<token>`

Deletes the token from the database. Returns 200, regardless whether the token existed or not.

***Input/Output***
```
-
```

#### POST `/apiToken/<tokenName>`
#### GET `/apiToken`
#### DELETE `/apiToken/<tokenName>`

#### POST `/register`
#### POST `/ltiStatus[?value=(true|false)]` ***TODO*** (evtl. PUT)
#### POST `/password` ***TODO*** (evtl. PUT)