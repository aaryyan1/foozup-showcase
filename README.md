# Foozup: foosball where your phone is the controller

> **Showcase only.** This repository shows the project with screenshots and a description. The source code is in a private repository and is **not** published here. See [Source code and usage](#source-code-and-usage).

Foozup is a 3D foosball game I designed and built for playing with friends in one room. A laptop or TV shows the table, and each player's phone becomes their rods. Scan a QR code, pick a side and play. There is no app to install on the phone, and the game runs offline over your own Wi-Fi.

![A save in a live match, with a PlayStyle badge and commentary](screenshots/01-save.jpg)

## Highlights

- **Phones as controllers**: swipe to shoot, angle the swipe to aim, drag to slide the rod, and hold to lift it. A slow swipe is a soft pass and a fast flick is a power shot.
- **1v1 to 4v4**: one player runs all four rods, or a team splits them. The computer fills any empty side at four difficulty levels.
- **Skill first**: timed rebounds send a shot back faster than it came, shot energy stops spamming, and goals always come from play.
- **Three assist levels**: Rookie helps with aim and rod switching, Pro helps less, and Legend is mostly manual. Different levels can play each other.
- **Three modes**: Classic (first to a target), Timed (with a golden goal) and Arcade, with 12 power-ups such as Fireball, Brick Wall, Freeze and Earthquake.
- **Players that matter**: every figure has ratings and PlayStyles that change how it plays, from curling shots to a keeper with a longer reach.
- **Matchday feel**: about 30 goal celebrations, slow-motion replays, kick-off line-ups, five cameras, a reacting crowd and 13 stadiums besides the classic arena.
- **Live commentary**: seven commentator pairs react to the score, shot speed and players, using neural voices that run on the laptop.

## Screenshots

### Lobby: join by QR code, choose teams and set up the match
![Lobby](screenshots/02-lobby.jpg)

### Goal: the scorer celebrates
![Goal celebration](screenshots/03-goal-celebration.jpg)

### Slow-motion replay from the side of the table
![Goal replay](screenshots/04-goal-replay.jpg)

### Arcade mode: power-ups drop on the pitch
![Arcade power-ups](screenshots/05-arcade-power-ups.jpg)

### Kick-off line-ups
![Line-ups](screenshots/06-line-ups.jpg)

### Squad view: ratings, and what each PlayStyle does on the table
![Squad and PlayStyles](screenshots/07-squad-and-playstyles.jpg)

### Arcade settings: choose the power-ups and how often they appear
![Arcade settings](screenshots/08-arcade-settings.jpg)

### Team picker
![Team picker](screenshots/09-team-picker.jpg)

### On the phone: shot pad, live mini-map, rod buttons and slider
![Phone controller](screenshots/10-phone-controller.jpg)

### On the phone: pick a side
![Phone lobby](screenshots/11-phone-lobby.jpg)

*All screenshots are taken from the running game. The clubs, players and venue names in them are invented for the demo.*

## How it works

The laptop runs a small local server. The game page draws the table and runs the physics and rules, while phones open a web page and send their touches over WebSockets. The server passes messages between them, so nothing leaves the local network.

## Tech

| Area | What it uses |
|---|---|
| Game | JavaScript with Three.js (WebGL), and no build step |
| Physics and rules | Written for the game: ball, rods, assists, computer opponents and power-ups |
| Characters and stadiums | Generated in code, including hair, faces, kits, stands and crowd |
| Phone controller | Plain HTML, CSS and JavaScript touch controls in the browser |
| Server | Node.js with WebSockets |
| Commentary voices | Piper neural text-to-speech, run locally from a Python process |
| Teams | JSON files, so squads can be edited without touching the code |
| Platforms | macOS and Windows, from one shared codebase |

About 14,000 lines of code, including the commentary script.

## Source code and usage

The source code is **private** and is not part of this repository.

© 2026 Aaryyan Bahl. All rights reserved. No license is granted to copy, modify, distribute or use this project, its screenshots or its design. See [LICENSE](LICENSE).

If you're a recruiter or hiring manager and want a walkthrough or a live demo, contact me on [LinkedIn](https://www.linkedin.com/in/aaryyan-bahl) or through my [GitHub profile](https://github.com/aaryyan1).
