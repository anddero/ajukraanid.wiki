JSON AGREEMENT
--------------

Insert URL (Static page)

Start New Game

	- Client: 
	    - {"Action":"CreateGame"}
	- Server: 
	    - {"Action":"NewGame","Code":7488}

Join Existing Game (+ Insert Name)

	- Client: 	
	    - {"Action":"JoinGame", "Code":8712,"Name":"blabla"}
	- Server: 	     Fetch State Response
	    - {"Action":"FetchState","State":"Lobby","Data":["Nils","Emil","Aivar","Andero"]}
	    - {"Action":"FetchState","State":"Error","Data":"Did not find such game with game code: 1574"}
            - {"Action":"FetchState","State":"Error","Data":"Such username is already taken."}


Fetch State (Background process, periodic)

	- Client:
	    - {"Action":"FetchState", "GameCode":1234}
	- Server:
            - {"Action":"FetchState","State":"Success","Data":"Success message."}
            - {"Action":"FetchState","State":"Error","Data":"Error message."}
            - {"Action":"FetchState","State":<string>,"Data":<JSONObject/anytype>}

Submit Answer (Player answers a question with a custom answer)

	- Client:
	    - {"Action":"SubmitAnswer", "Code":1234, "Name":"Nils", "QuestionNumber":6, "Answer": "blabla"}
	- Server:
	    - {"Action":"FetchState", "State":"Success", "Data":"Your answer was submitted."}

Give Points: (Everyone is grading answers to the previous question)
      
    - Client:
        - {"Action":"GivePoints", "Code":1734, "QuestionNumber":1, "Name":"Nils", "Target":"Aivar"}
    - Server: 
        - {"Action":"FetchState","State":"Success","Data":"Your points were given to Aivar"} 
        - {"Action":"FetchState","State":"Error","Data":"Question number does not match the current game's state"}
        - {"Action":"FetchState","State":"Error","Data":"Can not give points, beacause you already gave points"}
        - {"Action":"FetchState","State":"Error","Data":"You can not give points to yourself"}

Score: (Players can see the game results)
    
    - Client
        - {"Action":"GetPoints", "Code":1642}
    - Server
        - {"Action":"FetchState","State":"Points","Data":[{"name":"Nils","points":0},{"name":"Emil","points":0},
                                           {"name":"Aivar","points":0},{"name":"Andero","points":0}]}

Query Answer: (Get all the answers)
    
    - Client:
        - {"Action":"GetAnswers", "Code":1152, "QuestionNumber":6}
    - Server:
        - {"Action":"FetchState", "State":"GetAnswers", "Data":[{"answer":"ABC","name":"Andero"}, {"answer":"CDE","name":"Nils"}]}
    
Begin Game:

    - Client: 
        - {"Action":"BeginGame", "Code":4623}
    - Server: 
        - Fetch State Response
