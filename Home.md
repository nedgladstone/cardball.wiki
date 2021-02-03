# CardBall Hackathon Project

## Project Plan
* Download The Mole and try to learn from it
    * Mole makes direct SQL calls using JDBC, so no JPA
    * MVC layout was enlightening
    * JS code was enlightening
* Search for Micronaut examples that use EclipseLink
    * Start with this tutorial that uses Hibernate instead https://guides.micronaut.io/micronaut-data-access-jpa-hibernate/guide/index.html 
    * Later try to replace Hibernate with EclipseLink?
* Create a project in Rally to track work
* Do a Micronaut tutorial
    * https://guides.micronaut.io/micronaut-data-access-jpa-hibernate/guide/index.html 
* Finalize scope of demo project
    * Reuse baseball card database from WhizKids Hackathon
    * Was that ever persisted as an actual database, or was it just read in from CSV and stored in memory?
    * Game simulator using historical stats and card images
        * Choose teams by looping through positions and choosing players for each position (later including extras?)
        * Filter criteria for choices (year, +/- on year, league, team, card set)
        * Place defensive players' card images on a field
        * Use simple randomization taking into account pitcher and batter stats to play
        * No coach interaction at first
        * Batted/thrown ball animation?
        * Potential coach interaction later - bunt, pinch hit, relief pitcher, defensive switch (enforce no reentry)
        * Scoreboard
        * Apply rules about when game ends
        * Final screen with scorecard
* Build backend of demo
    * Postgres db with schema:
        * Card {id, set, number in set, player name, team, status, notes, image}
        * Card Set {id, publisher, year, cards}
        * Card Image {id, card, data blob}
        * Team {id, team name}
        * Player {id, card}
        * Player Game Stats {id, player, at bats as hitter}
        * Pitcher Game Stats {id, player, at bats as pitcher}
        * At Bat {id, game, inning, batter in inning, pitcher, batter, hitting result, hit location, outs caused, bases stolen, rbi, run scored}
        * Game {id, visiting team, home team, innings, scorecard}
        * Inning {id, game, inning number, visiting team score, home team score, at bats}
    * How to build the PG schema?
        * Model entity-relationship diagram?
        * Manual table creates?
        * Java objects?
    * One-time read of CSV file or web scrape to get a set of cards and populate a pg db
        * Copy from WhizKids Hack
    * One-time web scrape to get player stats into db
        * Find player by name: http://lookup-service-prod.mlb.com/json/named.search_player_all.bam?sport_code=%27mlb%27&name_part=%27hutton%25%27 
        * Player season hitting stats: http://lookup-service-prod.mlb.com/json/named.sport_hitting_tm.bam?league_list_id=%27mlb%27&game_type=%27R%27&season=%272017%27&player_id=%27493316%27 
        * Player season pitching stats: http://lookup-service-prod.mlb.com/json/named.sport_pitching_tm.bam?league_list_id='mlb'&game_type='R'&season='2017'&player_id='592789' 
    * One-time web scrape to get card images into db
        * Copy from WhizKids Hack
    * Micronaut server
        * What are the endpoints?
* Build frontend of demo
    * JavaScript/React frontend
    * Screens:
        * Team assembly (loop through positions {scroll through card images + name + team + year + stats; pick player})
            * It 1: all cards from position displayed
            * It 2: name the team and save in db
            * It 3: prefilter by league, team, year, year range, card set
            * It 4: search by player name
        * Game play (loop through innings {loop through teams{loop through lineup{batter/pitcher matchup; check inning completion; check game completion}}}
            * It 1: text description of what happens
            * It 2: show player cards in proper locations on field
            * It 3: batted and thrown ball animations
            * It 4: substitutions
            * It 5: choose ballpark and use an aerial photo of actual ballpark
        * Scorecard when game is complete
            * It 1: text description of box score
            * It 2: actual scorecard
            * It 3: write team stats to db
            * It 4: write player stats to db
* Test

## Micronaut
https://micronaut.io/index.html 
https://guides.micronaut.io/creating-your-first-micronaut-app/guide/index.html 

## ? Persistence Framework
Haven't decided which persistence framework to use yet. I'd like to use EclipseLink, because it's what we use at work, but might have to settle for Hibernate, because I can't tell if Micronaut supports EclipseLink. TBD

## PostgreSQL database
https://www.postgresql.org/ 

## Gradle
Build utility for the backend
https://gradle.org/ 

## JavaScript
Language for web client frontend
https://www.javascript.com/ 

## React
JavaScript library for building responsive frontends
(IF we have time)
https://reactjs.org/

## Git
Source code control tool (this is the local client needed to interact with GitHub
https://git-scm.com/ 

## GitHub
Web server to host source code
https://github.com/nedgladstone/microwhiz 

## Cygwin
bash shell environment for Windows
https://www.cygwin.com/ 

## SDKMAN!
Package manager for Cygwin
https://sdkman.io/