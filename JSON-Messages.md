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
    "Action": "FetchState",
    "State": "Success",
    "Data": "You have successfully created a new game"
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
Client:
```
{
    "Action": "StartGame",
    "Code": 4623
}
```
Server (FetchState response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Game successfully started"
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
Server (response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": <success message string>
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": <error message string>
}
```
```
{
    "Action": "FetchState",
    "State": "Answering",
    "Data": "On a scale from squirrel to whale, how liberal is Russia?"
```
```
{
    "Action": "FetchState",
    "State": "Grading",
    "Data": [
        {
            "answer": "ABC",
            "name": "Andero"
        },
        {
            "answer": "CDE",
            "name":"Nils"
        }
    ]
}
```
```
{
    "Action": "FetchState",
    "State": "Points",
    "Data": [
        {
            "name": "Nils",
            "points": 0
        },
        {
            "name": "Emil",
            "points": 0
        },
        {
            "name": "Aivar",
            "points": 0
        },
        {
            "name": "Andero",
            "points": 0
        }
    ]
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
    "QuestionNumber": 6,
    "Answer": "blabla"
}
```
Server (FetchState response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Your answer was submitted."
}
```

## Give Points:
All players are grading answers to the previous question.
      
Client (request):
```
{
    "Action": "GivePoints",
    "Code": 1734,
    "QuestionNumber": 1,
    "Name": "Nils",
    "Target": "Aivar"
}
```
Server (FetchState response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Your points were given to Aivar"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Question number does not match the current game's state"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Can not give points, because you already gave points"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "You can not give points to yourself"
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
