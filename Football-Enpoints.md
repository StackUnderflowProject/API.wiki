### Football matches ⚽

| method | path                                                                      | required login | description                                                                                             |
| :----: | ------------------------------------------------------------------------- | :------------: | ------------------------------------------------------------------------------------------------------- |
|  GET   | /footballMatch<code>/</code>                                              |       ✖️       | returns all of the football matches                                                                     |
|  GET   | /footballMatch<code>/countBySeason/:season</code>                         |       ✖️       | returns the number of football matches in certain season                                                |
|  GET   | /footballMatch<code>/filterByLocation/:longitude/:latitude/:radius</code> |       ✖️       | returns football matches that are in radious distance from the point provided by longitude and latitude |
|  GET   | /footballMatch<code>/filterByDateRange/:startDate/:endDate</code>         |       ✖️       | returns football matches that have its date inbetween start and end date                                |
|  GET   | /footballMatch<code>/filterBySeasonAndTeam/:season/:team</code>           |       ✖️       | returns football matches that have the specified season and team                                        |
|  GET   | /footballMatch<code>/filterByTeam/:teamId</code>                          |       ✖️       | returns football matches in which the specified team played in                                          |
|  GET   | /footballMatch<code>/filterByStadium/:stadium</code>                      |       ✖️       | returns football matches, that were on the specified stadium                                            |
|  GET   | /footballMatch<code>/filterBySeason/:season</code>                        |       ✖️       | returns football matches that were played in specified season                                           |
|  GET   | /footballMatch<code>/filterByDate/:date</code>                            |       ✖️       | returns football matches that were played on specified date                                             |
|  GET   | /footballMatch<code>/:id</code>                                           |       ✖️       | returns a football match by specified id                                                                |
|  POST  | /footballMatch<code>/</code>                                              |       ✔️       | creates a new football match                                                                            |
|  PUT   | /footballMatch<code>/:id</code>                                           |       ✔️       | updates a football match with provided information                                                      |
| DELETE | /footballMatch<code>/:id</code>                                           |       ✔️       | deletes a football match with the specified id                                                          |

---

### Football stadiums 🏟️

| method | path                                                                                             | required login | description                                                                                                                                 |
| :----: | ------------------------------------------------------------------------------------------------ | :------------: | ------------------------------------------------------------------------------------------------------------------------------------------- |
|  GET   | /footballStadium<code>/</code>                                                                   |       ✖️       | returns all of the football stadiums                                                                                                        |
|  GET   | /footballStadium<br><code>/filterBySeasonAndLocation/:season/:longitude/:latitude/:radius</code> |       ✖️       | returns footballs stadiums that are in the specifed season and aswell in radious distance from the point provided by longitude and latitude |
|  GET   | /footballStadium<code>/filterByLocation/:longitude/:latitude/:radius</code>                      |       ✖️       | returns footballs stadiums that are in radious distance from the point provided by longitude and latitude                                   |
|  GET   | /footballStadium<code>/filterBySeason/:season</code>                                             |       ✖️       | returns football stadiums that were being in use for matches in specified season                                                            |
|  GET   | /footballStadium<code>/getByTeam/:id</code>                                                      |       ✖️       | returns football stadiums that belongs to specified team                                                                                    |
|  GET   | /footballStadium<code>/:id</code>                                                                |       ✖️       | returns a football stadium by specified id                                                                                                  |
|  POST  | /footballStadium<code>/</code>                                                                   |       ✔️       | creates a new football stadium match                                                                                                        |
|  PUT   | /footballStadium<code>/:id</code>                                                                |       ✔️       | updates a football stadium with provided information                                                                                        |
| DELETE | /footballStadium<code>/:id</code>                                                                |       ✔️       | deletes a football stadium with the specified id                                                                                            |

---

### Football standings 🏆

| method | path                                                               | required login | description                                                          |
| :----: | ------------------------------------------------------------------ | :------------: | -------------------------------------------------------------------- |
|  GET   | /footballStanding<code>/</code>                                    |       ✖️       | returns all of the football standings through seasons                |
|  GET   | /footballStanding<code>/filterBySeasonAndTeam/:season/:team</code> |       ✖️       | returns football standings for specified season and team             |
|  GET   | /footballStanding<code>/filterByTeamName/:teamName</code>          |       ✖️       | returns football standings for a specified team name through seasons |
|  GET   | /footballStanding<code>/filterByTeam/:team</code>                  |       ✖️       | returns football standings for a specified team id through seasons   |
|  GET   | /footballStanding<code>/:id</code>                                 |       ✖️       | returns a football standing by specified id                          |
|  POST  | /footballStanding<code>/</code>                                    |       ✔️       | creates a new football standing match                                |
|  PUT   | /footballStanding<code>/:id</code>                                 |       ✔️       | updates a football standing with provided information                |
| DELETE | /footballStanding<code>/:id</code>                                 |       ✔️       | deletes a football standing with the specified id                    |

---

### Football teams 👕

| method | path                                              | required login | description                                        |
| :----: | ------------------------------------------------- | :------------: | -------------------------------------------------- |
|  GET   | /footballTeam<code>/</code>                       |       ✖️       | returns all of the football teams through seasons  |
|  GET   | /footballTeam<code>/name</code>                   |       ✖️       | returns football teams names                       |
|  GET   | /footballTeam<code>/name/:season</code>           |       ✖️       | returns football teams names in a specified season |
|  GET   | /footballTeam<code>/filterBySeason/:season</code> |       ✖️       | returns football teams for a specified specified   |
|  GET   | /footballTeam<code>/:id</code>                    |       ✖️       | returns a football team by specified id            |
|  POST  | /footballTeam<code>/</code>                       |       ✔️       | creates a new football team match                  |
|  PUT   | /footballTeam<code>/:id</code>                    |       ✔️       | updates a football team with provided information  |
| DELETE | /footballTeam<code>/:id</code>                    |       ✔️       | deletes a football team with the specified id      |

---