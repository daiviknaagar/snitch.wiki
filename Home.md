# snitch
Creates space for a group of people to chat anonymously. A client can create an account and sign in. The client then needs to join a room wherein people can send messages anonymously.

***

## techStack
* **Socket.io** - manages the chats, connects users who entered the same room, and emits messages sent by them.
* **MongoDB** - to store user info and messages of different groups seperately.
* **ExpressJS** & **NodeJS** - for the backend.
* **ReactJS** - for the frontend.
* **Axios** - for request handling(get/post).
* **BCrypt** - for encryption/hashing of user credentials.