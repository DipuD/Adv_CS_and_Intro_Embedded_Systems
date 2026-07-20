# GyroMaze
## A Motion-Controlled Maze Game on Raspberry Pi

GyroMaze is a dynamic, motion-driven maze game developed for the Raspberry Pi 3 Model B[cite: 1]. Utilizing the Sense HAT's built-in gyroscope and accelerometer, players navigate a procedurally generated maze by physically tilting the device[cite: 1]. The project was developed by Group 1 as part of the coursework at Uppsala University's Department of Information Technology[cite: 1].

## Key Features

* **Motion-Based Navigation:** Translates physical pitch and roll from the Sense HAT gyroscope into in-game movement, utilizing an exponential moving average filter and an 8-degree deadzone for smooth control[cite: 1].
* **Procedural Maze Generation:** Implements a randomized Kruskal's algorithm alongside a disjoint set union (DSU) data structure to generate unique, perfect mazes for every playthrough[cite: 1].
* **Dynamic Reachability:** Uses Breadth-First Search (BFS) to mathematically verify that all dynamically placed obstacles and collectibles do not block the player's critical path to the exit[cite: 1].
* **Accessibility Engineering:** Includes alternative keyboard input methods and three distinct color palettes (Protan, Deutan, and Tritan) to support players with motor limitations and color-vision deficiency (CVD)[cite: 1].
* **Shake-to-Select:** Leverages the accelerometer to detect sharp force spikes, allowing users to select menu options and advance levels by shaking the device[cite: 1].

## Technical Stack

* **Hardware:** Raspberry Pi 3 Model B, Sense HAT[cite: 1].
* **Language:** Python 3[cite: 1].
* **Libraries:** Pygame, SenseHat library[cite: 1].
* **Display:** External monitor output (compatible with VNC or direct HDMI connection)[cite: 1].

## System Architecture

* **Input Handler:** Manages keyboard and Sense HAT motion inputs independently from the core game logic[cite: 1].
* **Game Manager:** Controls level progression, score tracking, and active color palettes[cite: 1].
* **Maze and Player Logic:** Handles the procedural generation grid, wall collision detection, and coordinate mapping[cite: 1].
* **Data Persistence:** Preserves player settings, names, and high scores across different game lifecycles[cite: 1].

## Project Contributors

* Dipon Deb Dipu[cite: 1]
* Ananthapathmanabhan Ratheesh Kumar[cite: 1]
* Lam Ba Son Ngo[cite: 1]
* Tanay Singh[cite: 1]