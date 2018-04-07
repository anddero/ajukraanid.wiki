# JSON MESSAGES

## Create New Game

Client (request):
```
{
    "Action": "CreateGame"
}
```
Server (FetchState success response):
```
{
    "Action": "CreateGame",
    "Code": 1234
}
```
Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Too many active games, could not create a new instance"
}
```

## Join Existing Game

Client (request):
```	
{
    "Action": "JoinGame",
    "Code": 8712,
    "Name": "blabla"
}
```
Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "You have successfully joined the game"
}
```
Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Did not find such game with game code: 8712"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Cannot join the game at this point"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "The game is full: 8 players"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Such username is already taken."
}
```

## Start Game:
Client (request):
```
{
    "Action": "StartGame",
    "Code": 4623
}
```
Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Game successfully started"
}
```
Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Was not able to start the game because such game was not found."
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Cannot start the game at this point"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Not enough players to start the game, need at least 2"
}
```

## Fetch State
Periodic background process, queried by client once per second.

Client (request):
```
{
    "Action": "FetchState",
    "GameCode": 1234
}
```
Server (success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Some success message"
}
```
Server (error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "No game found with game code: 1234"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "The game with ID 1234 is in Error state"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "The game with ID 1234 is in an unrecognized state"
}
```
Server (Lobby response):
```
{
    "Action": "FetchState",
    "State": "Lobby",
    "Data": [
        "Nils",
        "Andero",
        "Aivar"
    ]
}
```
Server (Answering response):
```
{
    "Action": "FetchState",
    "State": "Answering",
    "Data": "What time is it?"
}
```
Server (Grading response):
```
{
    "Action": "FetchState",
    "State": "Grading",
    "Data": [
        {
            "Name": "Nils",
            "Answer": "dunno"
        },
        {
            "Name": "Andero",
            "Answer": "it's Chico time"
        },
        {
            "Name": "Aivar",
            "Answer": null
        }
    ]
}
```
Server (Results response):
```
{
    "Action": "FetchState",
    "State": "Results",
    "Data": [
        {
            "Name": "Andero",
            "Points": 0
        },
        {
            "Name": "Nils",
            "Points": 100
        },
        {
            "Name": "Aivar",
            "Points": 0
        }
    ]
}
```
Server (Inactive response):
```
{
    "Action": "FetchState",
    "State": "Inactive",
    "Data": null
}
```

## Submit Answer
Player answers a question with a custom answer.

Client (request):
```
{
    "Action": "SubmitAnswer",
    "Code": 1234,
    "Name": "Nils",
    "Answer": "blabla"
}
```
Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Your answer was submitted."
}
```
Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Did not find such game with game code: 1234"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Cannot submit an answer at this point"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Wrong username was given"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "You already answered the question"
}
```

## Give Points:
All players are grading answers to the previous question.
      
Client (request):
```
{
    "Action": "GivePoints",
    "Code": 1734,
    "Name": "Nils",
    "Target": "Aivar"
}
```
Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Your points were given to Aivar"
}
```
Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Game with such id was not found"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Cannot give points at the current moment"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Wrong username was given"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "You cannot give points to yourself"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Can not give points, because you already gave points"
}
```

## RemovePlayer
Kick a player from the lobby.

Client (request):
```
{
    "Action": "RemovePlayer",
    "Code": 1152,
    "Name": "TheLegend27"
}
```
Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Player successfully removed: TheLegend27"
}
```
Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Did not find such game with game code: 1152"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Cannot remove players at this point"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Invalid player name: TheLegend27"
}
```

## GetPoints (**DEPRECATED**)
Players can see the game results.

Client (request):
```
{
    "Action": "GetPoints",
    "Code": 1642
}
```
Server (FetchState response): **See FetchState responses list above.**

## GetAnswers (**DEPRECATED**)
Get all the answers.
    
Client (request):
```
{
    "Action": "GetAnswers",
    "Code": 1152,
    "QuestionNumber": 6
}
```
Server (FetchState response): **See FetchState responses list above.**

## GetQuestion (**DEPRECATED**)
Get the current question text.

Client (request):
```
{
    "Action": "GetQuestion",
    "Code": 1152
}
```
Server (FetchState response): **See FetchState responses list above.**
