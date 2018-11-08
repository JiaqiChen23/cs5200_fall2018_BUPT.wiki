Welcome to the cs5200_fall2018_BUPT wiki!

API Endpoint: stats.nba.com/stats/

This API provides a large amount of data about NBA start at 1947 till now, which is very comprehensive and accurate. Through using this API, we can get three domain objects: player, team, and draft. Also, some of the data in one object related to another object which can be seen as a relationship between them.

For player and team info, we use the "commonallplayers" endpoint with params: LeagueID, Season and IsOnlyCurrentSeason. Then we can get info related to the player including id, name, career year etc. At the same time, there is info related to the team including team id, team name, team city etc. 

For draft info, we use the "drafthistory" endpoint with param: LeagueID. Then we can get info including id, player name, year, team etc.

