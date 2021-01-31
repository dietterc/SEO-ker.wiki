# COMP 4050 Meeting Minutes
## 01/22
Members 
- John Manning
- Colton Dietterle
- Conner Kulbaski
- Gin (Meng Ching) Chiang

### Agenda:
1. Choose a leader
2. Discuss concepts for project
3. Choose team/project name
4. Hand in group names to TA

Project Concepts 
- Web application 
> - Using React for front end 
>> - Easy to learn, powerful
Brainstorm list - 
> Search algorithms visualizer
> ** 2 (or more!?) player web games (chess, etc.)
> Video Stream, live stream
> Audio visualizer
> Calendar app


Decided on a multiplayer game hosted on a web app, leaning towards a chess style turn based game to minimize latency issues and focus on the app development. 

TODO: This weekend - research frameworks/api’s or techniques for doing this, maybe also think about the game we will host. (either a pre made game like chess or a simple game like slither/pong)

Team name: Team n, n ∈ ℤ+

Decided on John as leader, John will email about voiding the 2% grade bonus. 


## 01/25
### Agenda:

1. Decide on game
2. Decide on Tech Stack.

Results of Meeting
* Tech Stack discussion
> * We decided on Next.js as our javascript framework.
> * Colton is looking into what that means for frontend/backend architecture
> * We will use google-trends-api - npm as the  API for the game data.
* Game outline finalised
> * We discussed making a lichess style website, an arcade game like pong or joust, a beer pong simulator, and party games like jackbox. 
> * We decided we are making a google search poker party game.
> * Inspired by The Higher Lower Game, the game works a bit like war. Each player is given a set of cards with various google search terms. They choose whichever one they think is the most searched, and bet “points” based on how sure they are that their card will be the highest. After everyone has played, the cards are revealed and the person with the highest searches wins the pot. 
* Decided on name for game
> * We are calling it SEO-ker
* Github repo created
> * We have agreed on some standards for merge and pull requests.
>> * Nobody accepts their own pull requests, they must be subject to code reviews by another team member.
>> * We merge the origin into the local branch, then the local branch back into the origin. 
>> * Each feature is a new branch.
> * We created the README, and added some descriptions of the project. 
* Next Time - Gin and John are working on the Documentation, setting up the files and writing more readme.
* Conner is looking up the API documentation, and Colton is looking into Next.js
* Meeting on Friday to start the user stories
