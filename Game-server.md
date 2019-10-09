# [DRAFT]


### API

| Endpoint | Request | Response |
|---|---|---|
| /start_game | POST `{ game_id: new_id }` | 200 Json with `game_id` and `board` of newly created round |
| /game/{game_id} | GET | 200 Json with current round complete state |
| /make_move/{game_id}| PUT <br/>`{ taken_space: player's move space index }`| 200 Json with `game_id` | 

Routing is defined in `/tictactoe_web/router.ex`
So in case of adding new endpoints, this file must  be also extended.

## Make move
### Initial idea for multiplayer
![image](https://user-images.githubusercontent.com/54677730/66429775-a9c2c100-ea10-11e9-9b27-494ff7bcfb3b.png)
Playing swapping players and applying this same logic

### Current make move implementation
Due to bot's logic getting exectuted differently then PvP logic.
Actually, it's getting executed together player's move is applied.
Current implementation at the moment looking differently. But it has a room to be shrinked to the previous scheme.
![image](https://user-images.githubusercontent.com/54677730/66430102-5309b700-ea11-11e9-9c2f-67c57c13ecbc.png)

