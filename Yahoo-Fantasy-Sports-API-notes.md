#### Where your apps are
https://developer.yahoo.com/apps/

#### API guide
https://developer.yahoo.com/fantasysports/guide/


#### Sample Yahoo Sports data, queries
https://developer.yahoo.com/fantasysports/guide/team-resource.html#team-resource-samples

https://developer.yahoo.com/fantasysports/guide/player-resource.html#player-resource-desc


#### Doing actual transactions: 
https://developer.yahoo.com/fantasysports/guide/transaction-resource.html#transaction-resource-PUT

#### Some queries
```
    # get all the players
    query = "game/nfl/players" 

    # get all the players, with draft analysis
    query = "game/nfl/players/draft_analysis" 

    # get all the players, with percent_owned
    query = "game/nfl/players/percent_owned" 

    # get all the players, with percent_owned AND draft analysis
    query = "game/nfl/players;out=draft_analysis,percent_owned" 

    # QBs, starting with number 50
    query = "game/nfl/players;out=draft_analysis,percent_owned;position=QB;count=25;start=50" 
```
