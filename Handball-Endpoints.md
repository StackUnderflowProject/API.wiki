### Handball matches 🤾

| method | path                                                                      | required login | description                                                                                             |
| :----: | ------------------------------------------------------------------------- | :------------: | ------------------------------------------------------------------------------------------------------- |
|  GET   | /handballMatch<code>/</code>                                              |       ✖️       | returns all of the handball matches                                                                     |
|  GET   | /handballMatch<code>/countBySeason/:season</code>                         |       ✖️       | returns the number of handball matches in certain season                                                |
|  GET   | /handballMatch<code>/filterByLocation/:longitude/:latitude/:radius</code> |       ✖️       | returns handball matches that are in radious distance from the point provided by longitude and latitude |
|  GET   | /handballMatch<code>/filterByDateRange/:startDate/:endDate</code>         |       ✖️       | returns handball matches that have its date inbetween start and end date                                |
|  GET   | /handballMatch<code>/filterBySeasonAndTeam/:season/:team</code>           |       ✖️       | returns handball matches that have the specified season and team                                        |
|  GET   | /handballMatch<code>/filterByTeam/:teamId</code>                          |       ✖️       | returns handball matches in which the specified team played in                                          |
|  GET   | /handballMatch<code>/filterByStadium/:stadium</code>                      |       ✖️       | returns handball matches, that were on the specified stadium                                            |
|  GET   | /handballMatch<code>/filterBySeason/:season</code>                        |       ✖️       | returns handball matches that were played in specified season                                           |
|  GET   | /handballMatch<code>/filterByDate/:date</code>                            |       ✖️       | returns handball matches that were played on specified date                                             |
|  GET   | /handballMatch<code>/:id</code>                                           |       ✖️       | returns a handball match by specified id                                                                |
|  POST  | /handballMatch<code>/</code>                                              |       ✔️       | creates a new handball match                                                                            |
|  PUT   | /handballMatch<code>/:id</code>                                           |       ✔️       | updates a handball match with provided information                                                      |
| DELETE | /handballMatch<code>/:id</code>                                           |       ✔️       | deletes a handball match with the specified id                                                          |

---

### Handball stadiums 🏟️

| method | path                                                                                             | required login | description                                                                                                                                 |
| :----: | ------------------------------------------------------------------------------------------------ | :------------: | ------------------------------------------------------------------------------------------------------------------------------------------- |
|  GET   | /handballStadium<code>/</code>                                                                   |       ✖️       | returns all of the handball stadiums                                                                                                        |
|  GET   | /handballStadium<br><code>/filterBySeasonAndLocation/:season/:longitude/:latitude/:radius</code> |       ✖️       | returns handballs stadiums that are in the specifed season and aswell in radious distance from the point provided by longitude and latitude |
|  GET   | /handballStadium<code>/filterByLocation/:longitude/:latitude/:radius</code>                      |       ✖️       | returns handballs stadiums that are in radious distance from the point provided by longitude and latitude                                   |
|  GET   | /handballStadium<code>/filterBySeason/:season</code>                                             |       ✖️       | returns handball stadiums that were being in use for matches in specified season                                                            |
|  GET   | /handballStadium<code>/getByTeam/:id</code>                                                      |       ✖️       | returns handball stadiums that belongs to specified team                                                                                    |
|  GET   | /handballStadium<code>/:id</code>                                                                |       ✖️       | returns a handball stadium by specified id                                                                                                  |
|  POST  | /handballStadium<code>/</code>                                                                   |       ✔️       | creates a new handball stadium match                                                                                                        |
|  PUT   | /handballStadium<code>/:id</code>                                                                |       ✔️       | updates a handball stadium with provided information                                                                                        |
| DELETE | /handballStadium<code>/:id</code>                                                                |       ✔️       | deletes a handball stadium with the specified id                                                                                            |

---

### Handball standings 🏆

| method | path                                                               | required login | description                                                          |
| :----: | ------------------------------------------------------------------ | :------------: | -------------------------------------------------------------------- |
|  GET   | /handballStanding<code>/</code>                                    |       ✖️       | returns all of the handball standings through seasons                |
|  GET   | /handballStanding<code>/filterBySeasonAndTeam/:season/:team</code> |       ✖️       | returns handball standings for specified season and team             |
|  GET   | /handballStanding<code>/filterByTeamName/:teamName</code>          |       ✖️       | returns handball standings for a specified team name through seasons |
|  GET   | /handballStanding<code>/filterByTeam/:team</code>                  |       ✖️       | returns handball standings for a specified team id through seasons   |
|  GET   | /handballStanding<code>/:id</code>                                 |       ✖️       | returns a handball standing by specified id                          |
|  POST  | /handballStanding<code>/</code>                                    |       ✔️       | creates a new handball standing match                                |
|  PUT   | /handballStanding<code>/:id</code>                                 |       ✔️       | updates a handball standing with provided information                |
| DELETE | /handballStanding<code>/:id</code>                                 |       ✔️       | deletes a handball standing with the specified id                    |

---

### Handball teams 👕

| method | path                                              | required login | description                                        |
| :----: | ------------------------------------------------- | :------------: | -------------------------------------------------- |
|  GET   | /handballTeam<code>/</code>                       |       ✖️       | returns all of the handball teams through seasons  |
|  GET   | /handballTeam<code>/name</code>                   |       ✖️       | returns handball teams names                       |
|  GET   | /handballTeam<code>/name/:season</code>           |       ✖️       | returns handball teams names in a specified season |
|  GET   | /handballTeam<code>/filterBySeason/:season</code> |       ✖️       | returns handball teams for a specified specified   |
|  GET   | /handballTeam<code>/:id</code>                    |       ✖️       | returns a handball team by specified id            |
|  POST  | /handballTeam<code>/</code>                       |       ✔️       | creates a new handball team match                  |
|  PUT   | /handballTeam<code>/:id</code>                    |       ✔️       | updates a handball team with provided information  |
| DELETE | /handballTeam<code>/:id</code>                    |       ✔️       | deletes a handball team with the specified id      |

---