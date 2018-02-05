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
PUT /users --> Create user
GET /users/:user-id/ --> Fetch user profile
POST /users/:user-id/ --> Edit user profile

Moments<br />
GET /moments/?user-id/ --> Gets moments for specific user
GET /moments/ --> Gets moments sorted by date
PUT /moments/ --> Create a moment

Captions<br />
GET /captions/?user-id --> Gets captions for specific user
GET /captions/:caption-id --> Gets specific caption
GET /captions/?moment-id --> Gets captions for moment

