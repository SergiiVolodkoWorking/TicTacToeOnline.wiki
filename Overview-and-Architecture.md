# Overview

# Architecture
The architecture of the solution was impacted by following major factors
- Possibility to play player vs player via browser
- Idea of having games stored and even being able to have game replays
- Impact of enterprise standards

Since 
it was not implemented the overall solution looks a bit over-engineered.

## Client-server separation

## Command and query separation

## Distributed Finite State Machine
|State|Event|New state|
|---|---|---|
|Not started| Start Game | Waiting Result|


![image](https://user-images.githubusercontent.com/54677730/66419720-7aa25480-e9fc-11e9-8736-f2efa8b4219e.png)