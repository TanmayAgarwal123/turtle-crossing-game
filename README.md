# Turtle Crossing Game

A Frogger-style arcade game in Python's `turtle` module. Guide the turtle from the bottom of the screen to the top through lanes of traffic; every successful crossing raises the level and speeds the cars up.

<img src="https://github.com/TanmayAgarwal123/turtle-crossing-game/assets/95555693/6cc0f7db-6b49-43a5-af88-3a169c06e494" alt="Turtle crossing screenshot" width="500" height="500">

## Gameplay

- Press the **Up** arrow to move the turtle forward 10 px. There is no going back.
- Cars in random colours spawn on the right and drive left.
- Reach the top (y > 280) to return to the start at the next level, with faster cars.
- Touch a car (closer than 20 px) and the game is over.

## How it is built

| File | Role |
|---|---|
| `main.py` | Screen set-up, key binding, and the game loop (a step every 0.1 s): spawn cars, move cars, check collisions and the finish line |
| `player.py` | `Player` class (a `Turtle`): starts at `(0, -280)`, `go_up()` and `reset()` |
| `car_manager.py` | `CarManager`: creates cars at random heights, moves them, and raises their speed by `MOVE_INCREMENT` each level (starting from 5 px per step) |
| `scoreboard.py` | `Scoreboard`: shows the current level and the "Game Over" message |

## Run it

```bash
git clone https://github.com/TanmayAgarwal123/turtle-crossing-game.git
cd turtle-crossing-game
python main.py
```

Needs Python 3 with Tk support. No third-party packages.

## License

See [LICENSE](LICENSE).
