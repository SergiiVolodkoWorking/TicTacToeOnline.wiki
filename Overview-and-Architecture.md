# [DRAFT]


# Overview

# Architecture
The architecture of the solution was impacted by following major factors
- Possibility to play player vs player via browser
- Idea of having games stored and even being able to have game replays
- Impact of enterprise standards

Since 
it was not implemented the overall solution looks a bit over-engineered.

## Client-server separation

![image](https://user-images.githubusercontent.com/54677730/66419720-7aa25480-e9fc-11e9-8736-f2efa8b4219e.png)
## Command and query separation

## Distributed Finite State Machine
The game state machine was split into the Client and the Server parts.
Responsibility of the server part
- Define players turn
- Apply player moves
- Define game situation (is there a winner or a draw)

Responsibility of client part
- Start a game
- Send player's moves
- Display current board situation
