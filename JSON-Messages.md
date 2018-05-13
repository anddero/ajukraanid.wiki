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
    "Code": 1234,
    "Token": "tio-Q_fNx3-ifcX0mhQ7JExnTwYAnLL4HEl-2kjLnqGNFAiP4GDw2KkTU9PiYLDR_vd0KQC7TBgxi6Eh-mcP_g=="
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
    "Data": "You have successfully joined the game",
    "Token": "cHFvd2lldWZoc2pkdXdrZWlyanN1ZGhleXJqcXdldWR5ZWhqc2Fpc2RoYXNkMTIwOTcvLQ=="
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
    "Code": 4623,
    "Token": "tio-Q_fNx3-ifcX0mhQ7JExnTwYAnLL4HEl-2kjLnqGNFAiP4GDw2KkTU9PiYLDR_vd0KQC7TBgxi6Eh-mcP_g=="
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
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Invalid token"
}
```

## Fetch State
Periodic background process, queried by client once per second.

Client (request):
```
{
    "Action": "FetchState",
    "Code": 1234,
    "Token": "tio-Q_fNx3-ifcX0mhQ7JExnTwYAnLL4HEl-2kjLnqGNFAiP4GDw2KkTU9PiYLDR_vd0KQC7TBgxi6Eh-mcP_g=="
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
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Invalid token"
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
    "Data": {
        "Question": "What time is it?",
        "TimeLeft": 13
    }
}
```
Server (Grading response):
```
{
    "Action": "FetchState",
    "State": "Grading",
    "Data": {
        "TimeLeft: 11,
        "Answers": [
            {
                "Name": "Nils",
                "Answer": "dunno"
            },
            {
                "Name": "Andero",
                "Answer": "it's Chico time"
            }
        ]
}
```
Server (Results response):
```
{
    "Action": "FetchState",
    "State": "Results",
    "Data":
        "TimeLeft: 13,
        "Scores": [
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
    "Answer": "blabla",
    "Token": "cHFvd2lldWZoc2pkdXdrZWlyanN1ZGhleXJqcXdldWR5ZWhqc2Fpc2RoYXNkMTIwOTcvLQ=="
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
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Invalid token"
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
    "Target": "Aivar",
    "Token": "cHFvd2lldWZoc2pkdXdrZWlyanN1ZGhleXJqcXdldWR5ZWhqc2Fpc2RoYXNkMTIwOTcvLQ=="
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
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Invalid token"
}
```

## RemovePlayer
Kick a player from the lobby.

Client (request):
```
{
    "Action": "RemovePlayer",
    "Code": 1152,
    "Name": "TheLegend27",
    "Token": "tio-Q_fNx3-ifcX0mhQ7JExnTwYAnLL4HEl-2kjLnqGNFAiP4GDw2KkTU9PiYLDR_vd0KQC7TBgxi6Eh-mcP_g=="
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
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Invalid token"
}
```

## GetPlayers
Get the list of players in a specific game.

Client (request):
```
{
    "Action": "GetPlayers",
    "Code": 1152,
    "Token": "tio-Q_fNx3-ifcX0mhQ7JExnTwYAnLL4HEl-2kjLnqGNFAiP4GDw2KkTU9PiYLDR_vd0KQC7TBgxi6Eh-mcP_g=="
}
```
Server (success response):
```
{
    "Action": "GetPlayers",
    "Players": [
        "Nils",
        "Aivar",
        "Andero"
    ]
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
    "Data": "Invalid token"
}
```

# Question Management
Update, delete and add questions to the database.

## Add Question
Add a new question to the database.

Client (request):
```
{
    "Action": "AddQuestion",
    "Text": "Is this the new game question?"
}
```

Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Question successfully added"
}
```

Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "A question with the same text already exists"
}
```

## Delete Question
Delete an existing question from the database.

Client (request):
```
{
    "Action": "DeleteQuestion",
    "Id": 123
}
```

Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Question successfully deleted"
}
```

Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Question with id 123 does not exist"
}
```

## Update Question

Client (request): Update an existing question in the database.
```
{
    "Action": "UpdateQuestion",
    "Id": 123,
    "Text": "Is this a new text?"
}
```

Server (FetchState success response):
```
{
    "Action": "FetchState",
    "State": "Success",
    "Data": "Question successfully updated"
}
```

Server (FetchState error response):
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Question with id 123 does not exist"
}
```
```
{
    "Action": "FetchState",
    "State": "Error",
    "Data": "Cannot update to the given text, a question with the given text already exists"
}
```

## Get Questions
View all questions in the database.

Client (request):
```
{
    "Action": "GetQuestions"
}
```

Server (success response):
```
{
    "Action": "GetQuestions",
    "Questions": [
        {
            "Id": 1,
            "Text": "A question?"
        },
        {
            "Id": 3,
            "Text": "Another question?"
        }
    ]
}
```
