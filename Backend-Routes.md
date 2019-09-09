# Backend Routes

## HTML
- `GET /` `StaticPagesController#root     
     

## API Endpoints

### <code>users</code>
- <code> POST api/users </code> - sign up
- <code> GET api/users/:id </code> - user profile page
- <code> GET api/users </code> - returns all users' information -- for search feature (?)


### <code>session</code>
- <code> POST api/session </code> - log in
- <code> DELETE api/session </code> - log out


### <code>essays</code>
- <code> POST api/essays </code> - save/publish a new essay
- <code> GET api/essays/:id </code> - display (show) page for single published essay
- <code> GET api/essays </code> - returns all essays, or relevant essays filtered by <code>data</code>/<code>params</code>
- <code> PATCH api/essays/:id </code> - edit a published essay
- <code> DELETE api/essays/:id </code> - delete a published essay


### <code>replies</code>
- <code> POST api/replies </code> - save/publish a new reply
- <code> GET api/replies/:id </code> - display (show) page for single reply (OLD -- will prob. display on essay page)
- <code> GET api/replies </code> - returns all replies, or replies filtered by <code>essay_id</code>
- - (probably nested under parent reply)
- <code> PATCH api/replies/:id </code> - edit a published reply
- <code> DELETE api/replies/:id </code> - delete a published reply


### <code>follow(ing)s</code>
- <code> POST api/follows </code> - follow another user
- <code> DELETE api/follows/:id </code> - unfollow another user

### <code>essay_plaudits</code>
- <code> POST api/essay_plaudits </code> - give plaudits to an essay
- <code> DELETE api/essay_plaudits/:id </code> - take away plaudits from an essay

### <code>reply_plaudits</code>
- <code> POST api/reply_plaudits </code> - give plaudits to a reply
- <code> DELETE api/reply_plaudits/:id </code> - take away plaudits from a reply

_No routes currently given for BONUS phases_