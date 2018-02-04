# Project Inception / Planning Page

### Process
our first step is to plan how our software should theoretically work and draw our systems and subsystems to understand the software design.

our second step is to list the API(s) that we would use and attempt basic code with them to understand their work, at the end of this step we would have a list of our chosen APIs.

our third step is to create database that contain all information from the APIs and start developing the system design and a basic recommendation system and attempt the hardest part imagined - get a basic recommendation from the system. also do testing plan and performance.

our fourth step is to saving information about our users and then improve the recommendation algorithm and do the music similarity by similar tags. also do testing plan and performance.

our fifth step is to make sure that our system are works properly and we ready for final release.	

### Initial Feature List

0. do research about witch platform and APIs we should work with.

1. create database and get all the information into the database in the best way for our system

2. try to get the information from our database- basic recommendation system   

3. improve the recommendation algorithm


### Initial Planning

![Iterations Diagram](https://github.com/avicohen89/Music-Similarity/blob/master/docs/iterasion.PNG)

#### time Estimation:
1. Iteration 0 :  estimated completion time- 1 month .
2. Iteration 1 :  estimated completion time- 1 month .
3. Iteration 2 :  estimated completion time- 3 month .
4. Iteration 3 :  estimated completion time- 2 month . 
5. Iteration 4 :  estimated completion time- 2 month . 



### Risk Management

|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 |Incompatibility of the YouTube API to the project needs|5|Use another platform|
| 2 |Incompatibility of the MusicBrainz API to the project needs|5|Use another platform|
| 3 |Incompatibility of the Last.fm API to the project needs|1|Use YouTube, MusicBrainz|
|4|Incompatibility of the Discogs API to the project needs|1|Use YouTube, MusicBrainz|
|5|choose wrong category for recommendation system|3|change the category|
|6|YouTube wont play in our system|4|check copyright|
|7|slow, low quality database|5|change the choose in MongoDB to another database|
|8|GUI are not friendly for the user|3|change GUI and suit for the user|
|9|not finding link for YouTube for a song in the database|4|the song probably are not popular and wont be display|
|10|slow algorithm|4|improve/change the algorithm|
|11|learning the APIs|2|research about API|
|12|update version for APIs|1|match the new version to the system|
|13|index of songs are wont update in Last.fm|2|use in YouTube|
|14|not finding external database that adapted to system needs|4|try to search by near country or age|
|15|change the purpose of the system|1|adopt the system|
|16|crash of YouTube or MusicBrainz|5|using another platform, getting all data that we need to private database|
|17|Node.js server are not connect|5|checking the connection, otherwise exit with error message|
|18|the time of transfer data is too long|4|getting all data the we need before|
|19|YouTube link are wont fit to the name of the song|3|compliance check between the name and name link |


## Development
The software will be developed on Visual Studio Code IDE and Notepad++ and will be tested on 
Google Chrome browser and Apple Safari browser, our API will include calandar API that we will choose at a later step, our database and website will be hosted on Google Firebase server.

### Tools
1. client side: html, CSS, JavaScript, JQuery
2. server side: Node.js
3. database: mongoDB


### Version Control
Using a master and branches. Each megre will be test and verify no collisions.

### Coding Convention
Code share will be via Github

### Initial Architecture
/*
![Deployment Diagram](https://github.com/avicohen89/Music-Similarity/blob/master/docs/Architecture.PNG)
*/
### Testing Strategy

e.g., we will write a manual acceptance test script for every major use case and automated unit tests for core functionality.