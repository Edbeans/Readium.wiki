# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - Returns the current user's information and displayed stories
+ `POST /api/users` - Sign up 

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `stories`
+ `GET /api/stories` - returns all stories (filtered by `data`/`params`)
+ `GET /api/stories/:id` - returns specific story
+ `POST /api/stories` - creates a story
+ `PATCH /api/stories/:id` - edit a story
+ `DELETE /api/stories/:id` - removes a story

### `applauds`
+ `POST /api/applauds` - applaud a story
+ `DELETE /api/applauds/:id` - un-applaud from a story

### `responses`
+ `POST /api/responses` - create a response to a story
+ `DELETE /api/responses/:id` - delete a response from a story

