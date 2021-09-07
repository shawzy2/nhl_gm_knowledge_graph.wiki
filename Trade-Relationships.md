# Trade Relationships

![Trade Relationships](https://user-images.githubusercontent.com/19720687/132420393-59cc3aa5-2faa-4d6b-8cf1-4b6e71dfe5f0.png)

### Summary
Trades between GMs are visually represented in a knowledge graph data structure (pictured ⬆️ ) where nodes (circles) represent a GM and edges (lines) represent a single trade between two GMs. 

Trade data was scraped from [nhltradetracker.com](http://www.nhltradetracker.com/user/trade_list_by_season/2021-22/1) for all trades from 2000-01 season to present. 

Selecting a node/edge and clicking 'View Details' (bottom right corner) will open a display that presents users with a list of previous trades by a GM.

### Current Value
Users can view a specific GM's past trade partners for any given season in a knowledge graph data structure.
 
This structure allows us to infer strong relationships between GMs who exhibit greater frequency in trading with each other.

Thus, when a GM becomes a buyer/seller at the trade deadline, we can guess which GMs will likely be in contact and prepare for trade negotiations.

### Future Extensions
* Calculating GM Trade Tendencies:
  * When users select a GM node and click 'View Details', we can present a table showing the frequency of player-types a GM will trade for.
  * For example, maybe we will find some GMs trade for prospects in their draft year + 2 seasons, but rarely trade for prospects older than that.
  * Having this information will give us an edge when thinking of pieces to include in trade packages.
* Generating Timelines for GM Trade Deadline Tendencies:
  * When users select a GM node and click 'View Details', we can present a line chart showing when a GM is likely to make a deadline trade. 
  * For example, maybe a GM will exhibit a tendency to sell players 14 days before the trade deadline. Another GM may exhibit a tendency to sell players 3-7 days before the trade deadline.
  * Having this information is critical to constructing an appropriate timeline to complete a deal. 
