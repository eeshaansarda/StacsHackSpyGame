# StacsHack Spy Game

A Discord bot that runs a social-deduction party game in text and voice channels: one guest is a secret spy, and everyone else has to work out who.

## 🎓 About

Built at the **StacsHack** hackathon (University of St Andrews) as a **team project**, using Java and [JDA](https://github.com/DV8FromTheWorld/JDA) 4.2.

## 🎮 What it does

Players join a game, are assigned to rooms of a party, and wander between them while chatting over voice. Everyone gets a private text channel to give the bot commands. One random player is the spy and receives a secret mission:

* **Plant microphone:** plant a mic in every room using `plant mic`, while alone in the room.
* **Follow movements:** spend more than half of the game in the same room as a randomly chosen target.

The partygoers win by voting out the spy; the spy wins by completing the mission. Rounds last **3 minutes**, with a time announcement each minute.

The rooms are the ballroom, dining room, bar, kitchen and cloakroom (the ballroom connects to the dining room and cloakroom; the dining room connects to the bar and kitchen).

## 🕹️ Commands

Server commands:

| Command | Effect |
| --- | --- |
| `!join` | Join the next game |
| `!start` | Start, once everyone is in the Pregame voice channel |
| `!reset` | Abandon the current game and start a new one |

Player commands (typed in your private channel during a game): `go <room>`, `look`, `pick up <item>`, `inv`, `drop <item>`, `eat`, `drink`, `dance`, `vote <username>`, `?` (help).

## 🧠 How it works

* `Bot` listens for messages and hands game commands to the current `Game`.
* `Game` builds the rooms and items, picks the spy and mission at random, and runs the one-minute timer.
* `Room` moves players into the voice channel of their current room and grants them access to it, so people only hear others in the same room.
* `SpyMission` is an abstract class implemented by the two missions, each with its own win check.

## ▶️ Run it

The server needs voice channels named after the rooms (`Ballroom`, `Dining Room`, `Bar`, `Kitchen`, `Cloakroom`) plus `Pregame`, and a category called `Private Channels`. Then create a bot token in the Discord developer portal and run:

```bash
export DISCORD_BOT_TOKEN=<your token>
./gradlew run
```

Needs a JDK. The Gradle build uses JCenter for dependencies, which has been retired, so the build may need its repositories updated. These steps come from the build files and the code; the bot was not run or built when writing this README.
