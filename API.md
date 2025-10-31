# Aces Server API v0.1

## Create Game
POST /v1/game

With a JSON body:

```jsonc
{
  "name": "My Cool New Game",
  "owners": [
    "U00000000", // first owner will be oauthed
    "U00000001", // all other owners will be checked to make sure their IDs are in the slack
  ],
  "gameplay": {
    "moves": ["cdiscard", "cplay", {"move": "cplayp", "card_filter": "murder"}, "bmove_d6", "draw"], // cplayp is to play a card on someone
    "cards": [
      "explosion",
      "murder",
      {"name": "reverse", "effect": "reverse_dir", "variations": ["red_", "green_", "blue_", "yellow_"]} // prepends the variation to the name when generating
    ],
    "max_players": 4,
    "pieces": ["boot", "knife", "bucket", "stool"], // must be at least max_players long if it exists
    "boards": ["board1", "board2"], // only one board if empty, otherwise must be at least two long
    "square_number": {
      "board1": 15,
      "board2": 30
    }
  },
  "win_condition": [{
    // other options are card_number, has_card (with a property of "card"), on_square (with a property of "square"),
    // played_card (with a property of "card"), and card_was_played_on (with a property of "card")
    "cond": "client_agreement",
    "number": 0.5 // half of clients have to agree, if 0 then at least one client has to say someone won (not advised)
  }],
  "lose_condition": [{
    "cond": "has_card", // see win_condition.cond
    "card": "explosion",
  }],
  "redirect_url": null // after slack oauth completes through the official redirect URL it'll redirect here
}
```

200 OK response:

```jsonc
{
  "error": false,
  "id": "00000000-0000-0000-0000-000000000000",
  "manage_id": "00000000-0000-0000-0000-000000000000", // used to perform sensitive actions
  "slack_oauth": "https://slack.com/oauth/v2/authorize?scope=profile&client_id=xxxxxxxx&redirect_uri=xxxxxxxx&team=T0266FRGM"
}
```

Error response:

```jsonc
{
  "error": true,
  "err_id": "missing_gameplay" // one of missing_(property with .s replaced with _s), invali
}
```

## Check status of game

GET /v1/game/{id}

May respond with an empty 404, empty 403 (slack oauth not completed or failed), or empty 200 (game activated and ready).

## Delete game

DELETE /v1/game/{id}

With a body consisting only of the manage_id.

## Update game

PUT /v1/game/{id}

With a body consisting of the contents of a Create Game request, however the primary owner cannot be changed. The response is the same as the response to a Create Game request.

## Create lobby

POST /v1/game/{id}/lobby

With a JSON body:

```jsonc
{
  "name": "My Cool Lobby",
  "public": true,
  "password": "My Cool Password" // only if public and it can be null if public, if private you have to share the lobby code
}
```

200 OK response:

```jsonc
{
  "error": false,
  "lobby_id": "00000000-0000-0000-0000-000000000000",
  "lobby_manage_id": "00000000-0000-0000-0000-000000000000"
}
```

## List lobbies

GET /v1/game/{id}/lobby

Responds with:

```jsonc
[
  {
    "name": "My Cool Lobby",
    "password": true,
    "id": "00000000-0000-0000-0000-000000000000"
  }
  // ...etc...
]
```

## Join lobby

WebSocket (secure only) /v1/game/{game_id}/lobby/{lobby_id}/{password or nothing}

## Lobby packets

All are JSON.

### Serverbound

#### Player Name

```jsonc
{"ty":"pname","name":"John Doe"}
```

#### Begin Game

```jsonc
{"ty":"begin","m":"00000000-0000-0000-0000-000000000000"} // m is the lobby manage ID
```

#### Play Move

```jsonc
{"ty":"play","moves":[{"m":"cplay","c":0}, "draw"]}
```

#### End Turn

```jsonc
{"ty":"end_turn"}
```

#### Alert: Win

```jsonc
{"ty":"awin","p":0}
```

#### Alert: Lose

```jsonc
{"ty":"alose","p":0}
```

### Clientbound

#### Invalid Password

```jsonc
{"ty":"invalid_pwd"}
```

#### Player Listing

```jsonc
{"ty":"plist","p":["John Doe","Jane Doe"],"y":0} // y is the index that you are
```

#### Alert: Turn

Alert that it is the players turn

```jsonc
{"ty":"aturn"}
```

#### Alert: Player Move

Alert that another player played a move.

```jsonc
{"ty":"amove","moves":["draw",{"m":"bmove_d6","r":4}]}
```

#### Roll Result

```jsonc
{"ty":"rres","res":4}
```

#### Draw Result

```jsonc
{"ty":"dres","res":"red_reverse","hand_loc":0}
```

#### Alert: Direction changed

```jsonc
{"ty":"adir","d":"for"} // "for" for clockwise or "rev" for counterclockwise
```

#### Alert: Game begun

```jsonc
{"ty":"abeg"}
```
