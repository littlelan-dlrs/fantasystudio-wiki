<font size="7" style="line-height: 1.2;">Game Interfaces</font>

All user interfaces in the game are currently designed by **LittleLan_DLRS**. In version 2.0.0, the game UI was reworked, and an intro screen was added.

In the current version, images, input boxes, buttons, and other elements in the game mainly use a rounded rectangle style.

> <font size="5">Intro Screen</font>

![Intro screen screenshot](../media/tap_to_start_ui.png)

Upon entering the game, the "Made With Unity" logo, studio logo, and safety notice are shown first, followed by the intro screen.
The intro screen mainly consists of the "Fantasy Line" title text and the small "Tap to Start" text below it, with a background of floating square particles and a music waveform at the bottom.
After tapping the screen, the game automatically jumps to the login screen.

> <font size="5">Home Screen</font>

![Home screen screenshot](../media/home_ui.png)

The background of the game home screen is a screenshot of the latest level in that version. The home screen contains entries for "Levels", "Weekly Race", "Challenge", and "Options". Clicking the first three buttons shows the specific introduction of that module; clicking "Options" jumps directly to the options screen.

> <font size="5">Level Selection Screen</font>

![Level selection screen screenshot](../media/menu_ui.png)

The level selection screen consists of a level list on the left and detailed level information on the right. The player's best record (score, crowns, diamonds, percentage) is displayed in the detailed information.

The color bar below each level name in the left slider adjusts according to the player's clear progress, and the number to the right of the level name indicates "level number / total levels".

After clicking the "→" button at the bottom right, the player can view more detailed information about the selected level (level designer, music author, difficulty tier, etc.),
and then choose to click the "←" button to go back or the "Start" icon to enter the level.

> <font size="5">Options Screen</font>

![Options screen screenshot](../media/settings_ui.png)

The game options screen is divided into three parts: Basic, Account, and Others.

Basic includes a preview screen, and players can adjust music delay, display quality, post-process effects, vertical synchronization, and anti-aliasing based on the preview feedback.

On the Account page, players can reset their display name, reset their password, and synchronize data. During synchronization, each key value is synced by choosing the higher of the two sets of data between local and cloud, ensuring that player data always reflects the best record during play.

In Others, players can click to view the official QQ group, Discord server, Bilibili official account, Netease Cloud Music radio, official website, credits, and user agreement, and can also delete local data (note that after deleting local data, the game will automatically sync cloud data on the next login. To completely delete personal data, it is recommended to contact the developer to delete the account).