# Staff Relationships

![Staff Relationships](https://user-images.githubusercontent.com/19720687/132424447-9ccf2662-db2e-4a68-88bb-e774097c8677.png)

### Summary
Relationships between a GM and their staff are visually represented in a knowledge graph data structure (pictured ⬆️ ) where nodes (circles) represent a staff member and edges (lines) represent a relationship. Nodes closer to the central node have longer relationships.

Staff directories for each team were scraped from team pages on [eliteprospects.com](https://www.eliteprospects.com/team/52/boston-bruins/2020-2021) and individual staff history were scraped from staff pages on [eliteprospects.com](https://www.eliteprospects.com/staff/3817/bruce-cassidy). 

Staff is color coded by the category of a job title (I decided these myself...easily adjustable) according to the following table:
| Coaching Staff  | Hockey Ops | Ownership / Executive  | Scouting | Support  |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Analyst  | Assoc. Coach  | CEO  | Dir. of Amateur Scouting  | Asst. Equipment Manager  | 
| Asst. GM/Asst. Coach  | Asst. Coach  | Chairman  | Dir. of Collegiate Scouting  | Athletic Trainer  | 
| Asst. General Manager  | Asst. GM/Asst. Coach  | Franchise Owner  | Dir. of European Scouting  | Equipment Manager  | 
| Dir. of Administration  | Coach  | Senior Advisor  | Dir. of Player Personnel  | Head Equipment Manager  | 
| Dir. of Analytics  | Conditioning Coach  |   | Dir. of Professional Scouting  | Massage Therapist  | 
| Dir. of Hockey Administration  | Development Coach  |   | Dir. of Recruitment  | Mental Coach  | 
| Dir. of Hockey Operations  | Dir. of Coaching  |   | Dir. of Scouting  | Physical Therapist  | 
| Director  | Dir. of Conditioning  |   | Scout  | Team Consultant  | 
| Ex. VP of Hockey Operations  | Dir. of Player Development  |   | Scouting Coordinator  | Team Manager  | 
| GM/Head Coach  | Dir. of Player Evaluation  |   |   | Youth Hockey Supervisor  | 
| General Manager  | Goalie Consultant  |   |   |   | 
| Hockey Operations Coordinator  | Goaltending Coach  |   |   |   | 
| Mgr. of Hockey Administration  | Head Coach  |   |   |   | 
| Pres. of Hockey Operations  | Player-Asst. Coach  |   |   |   | 
| President  | Skating Coach  |   |   |   | 
| Special Asst. to GM  | Skating/Skills Coach  |   |   |   | 
| Sr. VP of Hockey Operations  | Skills Coach  |   |   |   | 
| VP. of Hockey Operations  | Special Assignment Coach  |   |   |   | 
| Vice President  | Video Coach  |   |   |   | 

### Current Value
Users can view a specific GM's staff makeup (# of hockey ops staff, # of coaching staff, ...) and compare it to league averages.

Additionally, given the custom graph layout that places staff members with longer relationships closer to the GM node, we can infer which staff members' opinions weigh stronger on a GM.

Knowing which staff members are closer to a GM, in the event we are trading with a GM, we can offer players that 'close' staff members have prior relationships with (previously scouted players, players on previous rosters, ...).

### Future Extensions
* Integrate scouting history within 'View Details' display
  * Given we can get a list of scouts that attend NHL/AHL/CHL games, we can track each team's North American Scouting history.
  * Aggregation of scouting history into a consumable display will allow us to seamlessly identify which players NHL teams are interested in.
* Integrate prior player relationships in 'View Details' display
  * It seems when new GMs enter an organization, there is a detachment to the former GM's draft picks.
    * For example, Don Waddell became the Hurricanes GM before the 2018-19 season. Within months of his promotion, Waddell traded away Elias Lindholm and Noah Hanifan -- 2 former 5th overall picks. Since then, he's dealt Haydn Fleury and Jake Bean. Three seasons after taking over, the only remaining 1st round pick from the Hurricanes' Ron Francis era is Martin Necas.
  * On the flipside, when GMs join new organizations, they sometimes trade for players of their former teams.
    * For example, when Kevyn Adams took over in Buffalo, he traded for Eric Staal. These two won a cup together in 2006.
  * Integrating relationship data between current staff and players could assist in discovering new trade opportunities. 