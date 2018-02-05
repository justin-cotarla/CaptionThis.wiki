Meeting from 11h30 - 1h30

**Attended** <br />
Justin Cotarla, Jeremiah David Wreh, Krishna Patel, Yasmine Ghassemi, Constantina Roumeliotis, Maher Hassanain, Derek Yu, Zachary Bys

**Summary** <br />
Planning out data structures & assigning tasks

**Minutes** <br />
For every 1 user, there will be 0-many moments.<br />
For every 1 user, there will be 0-many captions.<br />
For every 1 moment, there will be 0-many captions.<br />

Users: ID | username, pass_hash<br />
Moments: ID, fk_user_ID | image_url, description, date_added<br />
Captions: ID, fk_moment_ID, fk_caption_ID | content, date_added<br />

/users/<br />
PUT /users --> Create user<br />
GET /users/:user-id/ --> Fetch user profile<br />
POST /users/:user-id/ --> Edit user profile<br />

Moments<br />
GET /moments/?user-id/ --> Gets moments for specific user<br />
GET /moments/ --> Gets moments sorted by date<br />
PUT /moments/ --> Create a moment<br />

Captions<br />
GET /captions/?user-id --> Gets captions for specific user<br />
GET /captions/:caption-id --> Gets specific caption<br />
GET /captions/?moment-id --> Gets captions for moment<br />

We then looked at the issues created in Git and assigned the tasks for Sprint 2.