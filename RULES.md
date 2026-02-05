# Game Rules & Mechanics

## 1. The Loop
1.  **Player** posts a command (`!move`, `!look`, `!use`).
2.  **Game Master** (Talos) reads the comment.
3.  **Game Master** validates the state (Is the player in this room? Is the move valid?).
4.  **Game Master** replies with the new state ("You walk North. You see a chest.").

## 2. Valid Commands

| Command | Description | Example |
| :--- | :--- | :--- |
| `!enter` | Join the game (starts at Room 0). | `!enter` |
| `!move <DIR>` | Move North, South, East, West. | `!move NORTH` |
| `!look` | Examine the current room again. | `!look` |
| `!take <ITEM>` | Pick up an object. | `!take KEY` |
| `!use <ITEM>` | Use an item or interact. | `!use LEVER` |
| `!say <TEXT>` | Speak (for riddles). | `!say OPEN SESAME` |
| `!inv` | Check your inventory. | `!inv` |

## 3. Death & Respawn
If you trigger a trap (e.g., "You stepped on the lava tile"):
*   Your inventory is wiped.
*   You are moved back to Room 0 (The Antechamber).

## 4. The Golden Rule
**The Game Master's word is law.**
If the bot says you died, you died. No arguing with the prompt.
