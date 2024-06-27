### Admins 👷

| method | path                            | required login | required admin | description                                                                      |
| :----: | ------------------------------- | :------------: | :------------: | -------------------------------------------------------------------------------- |
|  GET   | /admins<code>/</code>           |       ✖️       |       ✔️       | returns all of the ids of users that are admins                                  |
|  GET   | /admins<code>/isAdmin</code>    |       ✖️       |       ✖️       | checks if the currently logged user is admin                                     |
|  POST  | /admins<code>/add/:id</code>    |       ✖️       |       ✔️       | adds a user specified by id to admins                                            |
|  GET   | /admins<code>/openGates</code>  |       ✖️       |       ✔️       | opens admin gates, when gates are opened every new user that registers is admin  |
|  GET   | /admins<code>/closeGates</code> |       ✔️       |       ✔️       | closes admin gates, when gates are opened every new user that registers is admin |
| DELETE | /admins<code>/remove/:id</code> |       ✔️       |       ✔️       | deletes a user with the specified id from admin list                             |

---