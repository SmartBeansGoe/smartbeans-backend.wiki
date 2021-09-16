## Route Overview

### `/auth` routes

#### Login/Logout

- [POST `/auth/login/lti`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#post-authloginlti)
- POST `/auth/login/password`
- POST `/auth/login/debug/<username>/<course>`
- DELETE `/auth/logout/<token>`

#### Permanent API tokens

- POST `/auth/apiToken/<tokenName>`
- GET `/auth/apiToken`
- DELETE `/auth/apiToken/<tokenName>`

#### Other authentication routes

- POST `/auth/register`
- PUT `/auth/ltiStatus` ***TODO***
- PUT `/auth/password` ***TODO***

### `/user` routes

#### General data

- GET `/user/meta` ***TODO***
- PUT `/user/displayName` ***TODO***

#### Character

- GET `/user/character` ***TODO***
- PATCH `/user/character` ***TODO***

### `/courses` routes

#### Tasks

- GET `/courses/<courseid>/tasks`
- GET `/courses/<courseid>/tasks/<taskid>`
- GET `/courses/<courseid>/progress` ***TODO***

#### Submissions

- GET `/courses/<courseid>/tasks/<taskid>/submissions` ***TODO***
- POST `/courses/<courseid>/tasks/<taskid>/submissions` ***TODO***

#### Other

- GET `/courses/<courseid>/achievements` ***TODO***