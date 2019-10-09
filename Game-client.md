# [DRAFT]

Client FSM seems to be a bit complicated because it serves 2 functions:
- Manage UI state
- Manage Game state

In particular this complexity is in Waiting Result state.
During which app starts polling round state data from server.

This is a UI-level state that became a part of pure game-related State Machine.

![image](https://user-images.githubusercontent.com/54677730/66429690-7aac4f80-ea10-11e9-87ac-d04dee16f634.png)