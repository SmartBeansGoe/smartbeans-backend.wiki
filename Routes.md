## Route Overview

### `/auth` routes

#### Login/Logout

- POST `/auth/login/lti`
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