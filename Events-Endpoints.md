### Events 📃

| method | path                                                               | required login | description                                                                       |
| :----: | ------------------------------------------------------------------ | :------------: | --------------------------------------------------------------------------------- |
|  GET   | /events<code>/</code>                                              |       ✖️       | returns all of the events matches                                                 |
|  GET   | /events<code>/follow/:eventId</code>                               |       ✖️       | sets the following of the event in a toggle like fashion                          |
|  GET   | /events<code>/upcoming</code>                                      |       ✖️       | returns events that didn't happen yet                                             |
|  GET   | /events<code>/filterByHost/:hostId</code>                          |       ✖️       | returns events that are hosted by specified user (host)                           |
|  GET   | /events<code>/filterByLocation/:longitude/:latitude/:radius</code> |       ✖️       | returns events that in radious of the point with specified longitude and latitude |
|  GET   | /events<code>/filterByActivity/:activityName</code>                |       ✖️       | returns events with specified activity                                            |
|  GET   | /events<code>/filterByDate</code>                                  |       ✖️       | returns events that have specified date                                           |
|  GET   | /events<code>/:id</code>                                           |       ✖️       | returns an event by specified id                                                  |
|  POST  | /events<code>/</code>                                              |       ✔️       | creates a new event match                                                         |
|  PUT   | /events<code>/:id</code>                                           |       ✔️       | updates an event with provided information                                        |
| DELETE | /events<code>/:id</code>                                           |       ✔️       | deletes an event with the specified id                                            |

---