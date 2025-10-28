**Story: As a player, I want to join a multiplayer Bingo game so that I can play alongside others in real time.**

Task 4.1: Implement player authentication (username/session).

Task 4.2: Allow multiple players to join a lobby.

Task 4.3: Sync Bingo cards across players.

Task 4.4: Enable real-time updates via WebSocket or similar.

Task 4.4.1: If the session is continued, points get assigned per user

Task 4.4.2: Assure high standard of an UX while playing multiplayer 


**Story: As a developer, I want to declare the first player with a valid Bingo as the winner and end the round so that the game progresses fairly and efficiently.**

Task 4.5: Monitor first valid claim.

Task 4.6: Broadcast winner announcement to all players.

Task 4.7: Lock game board once winner is declared.

Task 4.8: Provide option to start a new round.


**Story: As a player, I want a point system that provides excitement to online lobbies.**

Task 4.9: Gain different quantities of points based on win type (little/big bingo)

Task 4.10: Save points round to round in a continued lobby

Task 4.11: Potentially have the ability to purchase a second card with points.

Task 4.12: Verify authentication, lobby, synchronization, real-time updates, winner logic, and points via unit, integration, and E2E.