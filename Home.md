Welcome to the cs5200_fall2018_BUPT wiki!

Please contact Jiaqi Chen (8573340676, chen.jiaq@husky.neu.edu) or Chao Wang(2023042656, chao0035@gmail.com) if there is any problem with the project, thank you!

**Problem Statement**: In this huge NBA networks, a huge amount of all kinds of information is not that easy to manage and process centralized. All the fans, players, team managers, and the sponsors are filled in all the data that are not processed.

**Proposed Solution**: To solve this problem, we design this database to let Fans can search, like and follow the teams and the players that they are interested in. At the same time, the draft information is also proposed to the users for a reminder. The team manager and the boss can bid and discuss the price with the sponsor, at the same time, Fans can shop for the items that are produced by the sponsor.

The three potential domain objects are the players, the teams and the drafts of each year. Then the three potential human users are the sponsor, fans and boss. 
The sponsor can sell items, bid price with the boss and signing players.
The boss can manage the team, pay the salary, view and reply advice from fans, bargain and discuss the sponsorship. Fans can like, search or follow the team or players, propose advice for the boss, and buy items.
As for relationships, a sponsor can provide items for a Fans, which is a user that can buy the item. Furthermore, it can sponsor the team and some players. Then a Fans can propose some advice for the boss. Then follow or like a team and some players. At the same time, users can communicate with each other. The boss can get sponsorship from sponsors, which include the bargain and discussion. At the same time, the boss manages the team and pay the players salary. In the domain objects, the team owns some players, the draft has the information of the players of which year the player was selected by which particular team.

![UML](images/WX20181210-202918@2x.png)

**API Endpoint**: stats.nba.com/stats/

This API provides a large amount of data about NBA start at 1947 till now, which is very comprehensive and accurate. Through using this API, we can get three domain objects: player, team, and draft. Also, some of the data in one object related to another object which can be seen as a relationship between them.

For player and team info, we use the "commonallplayers" endpoint with params: LeagueID, Season and IsOnlyCurrentSeason. Then we can get info related to the player including id, name, career year etc. At the same time, there is info related to the team including team id, team name, team city etc. 

For draft info, we use the "drafthistory" endpoint with param: LeagueID. Then we can get info including id, player name, year, team etc.

