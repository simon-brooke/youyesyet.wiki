## Local teams

People typically go out to canvas in teams. I've suggested in [Gamification and Scores](../issues/18) that it would be good for people to see stuff about what other people in local teams are doing.

It would also be good to have a mechanism for local teams to organise dates to go out canvassing, and places to meet up, and so on (and also to know where other nearby teams are working on particular nights so they don't overlap or clash).

So I think there probably has to be a mechanism for a canvasser to create a local team, and also a mechanism for a new canvasser to find existing local teams. 

So we need a *team* table in the database. My thoughts at this stage are:

* Any user can create a team;
* The user who initially created the team is its first organiser;
* Any user can apply to join any team, but doesn't become a member of the team until approved by an organiser;
* _Except that_, any user introduced by a team organiser will automatically become a member of the team(s) that person organises unless specifically excluded;
* An organiser can appoint another user to be an organiser;
* An organiser can exclude any user from the team.