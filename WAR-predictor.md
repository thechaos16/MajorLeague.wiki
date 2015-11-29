### Goal
- To predict next year's WAR for each player and for each team by summing players in the team
- This should be illustrated by the form of weighted average of previous cases and confidence interval <br>

#### Issues to handle
- What algorithms to implement (generally regression)
- How to give weights for each data (similarity measure)
- Consider only WAR or consider other facotrs as well (depth of other factor should be defiend)
- How to handle outside-park factors such as age, race, and so on

#### Inside DB
- WAR graphs by year for possible players (from Fangraphs)

#### Input
- Target player's WAR graph until previous year

#### Output
- Target player's WAR prediction