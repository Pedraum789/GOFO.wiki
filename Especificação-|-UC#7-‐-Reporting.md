<body lang=PT-BR style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


User Story   ID | US #7
-- | --
User Story   Name | Reporting
Actors | Player
Description | As a player   I like to be able explain   problems that faced   me   So I use reporting page to make   report to playground
Per condition | The player must   be register in system to make report
Post condition | Application allow   player to describe his problem when   he book playground or he booked playground and faced problems with playground owner.
Acceptance Criteria | Given Player can make report   describe problems he faced   When he book playground or he booked   playground and faced problems with playground owner.   Then he make report and send this report to application   admin to solve this problems and admin if he don’t   any solution he can delete this playground or he solve   problem admin can re-active this playground   .



<!--EndFragment-->
</body>


***
Fluxo Principal


<body lang=PT-BR style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


Actor Action | System Response
-- | --
1- player   enter his problem |  
  | 3- Admin solve   problem so system send message to player   problem is solved   and admin can re-active this playground.



<!--EndFragment-->
</body>


***
Fluxo de Exceção


<body lang=PT-BR style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


Actor Action | System Response
-- | --
1- player   enter his problem | 2-system send his report   to admin
  | 3- Admin can’t   solve problem so system send   message to player problem is not solved   and admin can delete this playground.



<!--EndFragment-->
</body>



