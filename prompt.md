Act as an expert game developer, UI/UX designer, and educational technology specialist. I need you to create a complete, interactive, single-file web-based minigame (using HTML, CSS, and JavaScript OR a single-file React component with Tailwind CSS) for primary school students. 

The game is a "Chinese 4-Character Idiom (??) Meaning Matching Game" disguised as an RPG boss battle.

Here are the exact requirements:

### 1. Game Concept & Mechanics
*   **Roleplay**: The player is a warrior fighting a big monster/boss. Both the player and the boss have Health Points (HP) with visual health bars.
*   **Core Loop**: The boss "attacks" by displaying a Chinese 4-character idiom. The player must defend and counter-attack by selecting the correct meaning of that idiom from 4 multiple-choice options.
*   **Combat Rules**:
    *   If the player chooses the *correct* meaning: The player deals damage to the boss. Play a visual attack effect.
    *   If the player chooses the *incorrect* meaning: The boss deals damage to the player. Play a visual damage effect on the player.
*   **Weapon Upgrade System**: The player starts with a basic weapon. For every 3 correct answers, their weapon upgrades visually and textually. The progression must be: Sword (Level 1) -> Spear (Level 2) -> Gun (Level 3) -> Shotgun (Level 4) -> Rifle (Level 5).
*   **Win/Loss Condition**: If the boss's HP reaches 0, the player wins (Victory screen). If the player's HP reaches 0, the player loses (Game Over screen). Include a "Play Again" button for both.

### 2. Data Structure (Crucial)
*   The idiom data must NOT be deeply hardcoded into the game logic. 
*   Create a clear, well-commented array of objects at the top of the JavaScript/state section called `idiomDatabase`. 
*   Leave explicit comments (e.g., `// ADD NEW IDIOMS HERE`) so I can easily add or modify the idioms and their meanings in the backend later.
*   The game logic should randomly select an idiom from this database and randomly generate 3 incorrect distractors from the other meanings in the database to form the 4 options.

### 3. UI, Art, and Aesthetics
*   **Target Audience**: Primary school students. The UI must be highly engaging, colorful, and visually appealing.
*   **Visuals**: Use CSS animations (like shaking when taking damage, bouncing when attacking). You can use emojis (e.g., ???, ??, ??) or generate simple SVG graphics to represent the player, the boss, and the current weapon.
*   **Layout**: 
    *   Top: Boss area (Boss graphic, Boss HP bar, Boss's idiom prompt).
    *   Middle: Player area (Player graphic, Player HP bar, Current Weapon indicator).
    *   Bottom: 4 large, clickable, colorful buttons for the meaning options.
*   **Feedback**: Show clear visual feedback for correct/incorrect answers (e.g., green checkmarks, red crosses, floating damage numbers).

Please generate the complete, self-contained code for this game. Ensure the code is clean, well-commented, and ready to run in a browser.
