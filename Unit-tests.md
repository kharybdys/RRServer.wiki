In programming, unit tests are small, self-contained scenarios that can be automatically tested on every version of the program. The goal is to ensure behaviour stays consistent.

For this, non-programmers can also help by describing scenarios for unit tests, using boards.
Eg, place a bot one step before a board laser, directed towards the board laser. Have it execute a move 2 or 3 and perform the logic of board lasers firing. End result should be no (extra) damage taken. The same startsituation but a move 1 should result in damage taken.

Or performing a move two+ in front of a hole.

You're invited to contribute and can also use boards to help describe it.
Eg, put a bot on coordinates (10, 7) of the board Vault (1,1 is topleft if the name vault is leftbottom) and execute boardmovement for phase 2. End result should be that the bot is on coordinates (11,7) and has not turned (this tests pusher movement comes after conveyor movement).
Execute it in phase 1, 3 or 5 and no movement is made. Execute it in phase 4 and the same scenario as phase 2 should happen (this tests phaser movement being specific to a phase).
