<font size="7" style="line-height: 1.2;">Game Events</font>

> <font size="5">Weekly Race</font>

In version 2.0.0, the original Challenge Mode was removed from the game, and the **Weekly Race** event was added.

Similar to the Challenge Mode in early versions of the official game, players must tap as accurately as possible at the guide boxes. Tap accuracy is judged in four tiers: Perfect, Great, Bad, and Miss.
A single tap only judges one guide box, and priority is given to the earliest guide box that has not been missed.
When a player taps accurately in succession and receives Perfect or Great judgments, the combo count increases; when a tap is judged Bad or Miss, the combo count resets.

In a single play, the maximum score a player can obtain is 10000, composed of judgment score (8500), combo score (500), and progress score (1000). The number of collectibles is unrelated to score calculation and is not counted toward the perfect standard.
The maximum judgment score obtainable from a single guide box is 8500/TaperCount, and different tap accuracies yield different scores;
The combo score obtainable in a single play is MaxCombo/TaperCount*500;
The progress score is determined by level progress; each 1% of progress increases the progress score by 10 points.
The player's overall accuracy is calculated as TotalAccuracy/TaperCount.

| Judgment Range | Judgment Tier | Obtainable Score | Accuracy |
|:-----:|:-----:|:-----:|:-----:|
| [-60ms, 60ms] | Perfect | MaxScore | 100% |
| [-140ms, -60ms)∪(60ms, 140ms] | Great | 70% * MaxScore | 70% |
| [-180ms, -140ms)∪(140ms, 180ms] | Bad | 20% * MaxScore | 20% |
| (180ms, +∞) | Miss | 0 | 0% |
| (-∞, -180ms) | No judgment | — | — |

**In the table above, a negative time value indicates an early tap, and a positive value indicates a late tap. A player's tap accuracy judgment is based on the difference between the tap moment and the standard moment, and is unrelated to the physical distance between the line and the guide box.**

During play, the upper right corner of the screen displays the player's real-time score, real-time accuracy, and combo count (Combo). The player's real-time accuracy only represents the accuracy of guide boxes already tapped; untapped guide boxes are not counted toward accuracy.

As with the original Challenge Mode, the game has a player leaderboard that displays real-time rankings based on the player's **score** (rankings are unrelated to overall accuracy).
The leaderboard data is updated in sync with the Weekly Race level.

The Weekly Race level is different each week, generally drawn from the following levels:
**The Summer Night, The Vinicunca, The Fate, The Empty World, The Clock Paradox, The Memories, The Qingming, The Polaris, The Spring Festival, The Ronin, The Preface, The Demiurge**.

> <font size="5">Endless Challenge</font>

In version 1.2.6, the **Endless Challenge** event was added to the game. Players can find the entry on the left side of the game home screen.
The mode is similar to the multiplayer mode in **Through The Fog**, but the Endless Challenge in Fantasy Line only supports single-player offline play.

In this event, the line keeps moving forward, and players need to control the line to turn, dodge obstacles, collect more Notes, and obtain a higher score.
After the player's score reaches 500, the line begins to accelerate; as the number of scenes the player advances through increases, the level difficulty also continuously increases.
At the same time, because pausing is not allowed during play and revival is not allowed after death, this event greatly tests the player's patience and willpower.

It is worth mentioning that after every 9 scenes the player passes through, the 10th scene is an obstacle-free scene filled with Notes, serving as a "reassurance" during play.

Like Challenge Mode, this event has a leaderboard that displays the nicknames and highest scores of the top 30 players worldwide.

![Endless Challenge screenshot](../media/activity-endlesschallenge.png)

> <font size="5">Qingming Activity</font>

In the 2026 Qingming Festival, a limited-time Qingming event was added to the game. The event period is Apr 4 to Apr 10, 2026.

Similar to the Mid-Autumn Festival event, during the event period, 15 fragments are hidden in the "The Qingming" level. Players need to find and collect these fragments to complete the puzzle and obtain rewards.
When a certain number of fragments are collected, players can obtain Note rewards; after collecting all 15 fragments, players can obtain the "The Qingming" level for free.

![2026 Qingming event screenshot](../media/activity-qingming.png)

> <font size="5">Mooncake Collecting</font>

In the 2024 Mid-Autumn Festival, this event first appeared in the game. In the 2025 Mid-Autumn Festival, the event briefly returned. In specific versions, players can enter the event page from the upper left corner of the home screen.

The gameplay is very simple. Each of five levels in the game hides one mooncake, and players need to find and collect the mooncakes while playing the levels.

After collecting all five mooncakes, players can return to the event page on the home screen to claim the "Jade Rabbit" skin.