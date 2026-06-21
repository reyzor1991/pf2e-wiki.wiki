
## Features

- Adds an XP notes button to the PF2e character sheet header.
- Lets you manually add XP with a reason.
- Automatically adds XP notes for combat rewards when combat is deleted by the active GM.
- Stores XP history in actor flags.

## XP History Behavior

- Adding XP creates a history entry and increases `actor.system.details.xp.value`.
- Removing a note only removes it from history.
- Removing a note does not roll back XP.

This module treats XP history as a lightweight log, not as the source of truth for current XP.

## Settings
<img width="532" height="127" alt="image" src="https://github.com/user-attachments/assets/2c52214b-30cd-4b58-b7bc-9578b7459204" />


## Menu

<img width="601" height="313" alt="image" src="https://github.com/user-attachments/assets/98020eed-48f3-4c0a-a9a3-de3825cfc2ca" />

<img width="649" height="394" alt="image" src="https://github.com/user-attachments/assets/3e05d1ed-aca3-4c03-b5af-ef9b81a3c11d" />
