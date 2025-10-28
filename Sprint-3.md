**Story: As a player, I want to announce when I achieve a (row/column/diagonal or Bingo) so that the game engine can check and confirm my claim.**

Task 3.1: Add "Claim Bingo" command.

Task 3.2: Implement algorithm to check rows, columns, and diagonals for completion.

Task 3.3: Trigger server validation on claim.

Task 3.4: Provide feedback (success/failure) to the player.


**Story: As a developer, I want to reject invalid Bingo claims so that players cannot win without meeting the winning condition.**

Task 3.5: Add logic for detecting false claims.

Task 3.6: Display warning/error message for invalid claims.

Task 3.7: Log rejected claims for audit/debugging.

Task 3.8: Test claim validation, rejection logic, feedback, and logging via unit, integration, and E2E.