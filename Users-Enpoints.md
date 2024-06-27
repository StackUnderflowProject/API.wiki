### Users 👤

| method | path                               | required login | description                                      |
| :----: | ---------------------------------- | :------------: | ------------------------------------------------ |
|  GET   | /users<code>/</code>               |       ✖️       | returns all of the users                         |
|  GET   | /users<code>/show/:id</code>       |       ✖️       | returns a user with specified id                 |
|  POST  | /users<code>/register</code>       |       ✖️       | creates a new user with provided information     |
|  POST  | /users<code>/login</code>          |       ✖️       | logs in the user and returns user with jwt token |
|  PUT   | /users<code>/profilePicture</code> |       ✔️       | sets the profile picture of the user             |
|  PUT   | /users<code>/update/:id</code>     |       ✔️       | updates a user with provided information         |
| DELETE | /users<code>/:id</code>            |       ✔️       | deletes a user with the specified id             |

---