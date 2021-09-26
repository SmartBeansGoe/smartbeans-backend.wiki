## Route Overview

### `/auth` routes

#### Login/Logout

- [POST `/auth/login/lti`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#post-authloginlti)
- [POST `/auth/login/password`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#post-authloginpassword)
- [POST `/auth/login/debug/<username>/<course>`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#post-authlogindebugusernamecourse)
- [DELETE `/auth/logout/<token>`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#delete-authlogouttoken)

#### Permanent API tokens

- [POST `/auth/apiToken/<tokenName>`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#post-authapitokentokenname)
- [GET `/auth/apiToken`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#get-authapitoken)
- [DELETE `/auth/apiToken/<tokenName>`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#delete-authapitokentokenname)

#### Other authentication routes

- [POST `/auth/register`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#post-authregister)
- [PUT `/auth/ltiEnabled`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#put-authltienabled)
- [PUT `/auth/password`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/auth-Routes#put-authpassword)

### `/user` routes

#### General data

- [GET `/user/meta`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/user-Routes#get-usermeta)
- [PUT `/user/displayName`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/user-Routes#put-userdisplayname)

#### Character

- [GET `/user/character`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/user-Routes#get-usercharacter)
- [PATCH `/user/character`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/user-Routes#patch-usercharacter)

### `/courses` routes

- [GET `/courses/<course>/meta`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescoursemeta)
- [GET `/courses/<course>/progress`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescourseprogress)

#### Tasks

- [GET `/courses/<course>/tasks`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescoursetasks)
- [GET `/courses/<course>/tasks/<taskid>`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescoursetaskstaskid)

#### Submissions

- [GET `/courses/<course>/tasks/all/submissions`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescoursetasksallsubmissions)
- [GET `/courses/<course>/tasks/<taskid>/submissions`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescoursetaskstaskidsubmissions)
- [GET `/courses/<course>/tasks/<taskid>/submissions/<submissionid>`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#get-coursescoursetaskstaskidsubmissionssubmissionid)
- [POST `/courses/<course>/tasks/<taskid>/submissions`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/courses-Routes#post-coursescoursetaskstaskidsubmissions)

#### Other

- GET `/courses/<course>/achievements` ***TODO***

### Other routes

- [GET `/info`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/Other-routes#get-info)
- [POST `/task`](https://github.com/SmartBeansGoe/smartbeans-backend/wiki/Other-routes#post-task)