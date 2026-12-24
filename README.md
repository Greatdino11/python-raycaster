# Raycaster in plain Python

A first-person maze I wrote in November 2023, with no game engine and no libraries. It uses only Python's built-in window toolkit, tkinter.

![A dim corridor of olive-colored walls seen in first person, with a pistol at the bottom and a small map in the corner](docs/maze.png)

The maze is a flat grid of ones and zeros. For every frame the program sends out 200 rays, measures how far each one travels before it hits a wall, and draws a taller strip the shorter the ray. That's what makes a flat map look 3D, and it's the same idea *Wolfenstein 3D* used in 1992. Walls fade to black with distance, a small map shows where you are, and an enemy follows you around.

## Run it

```bash
python3 main.py
```

W and S move, A and D turn. You need Tk 8.6 or newer, which comes with Python from [python.org](https://www.python.org/downloads/). The Python that comes with Apple's Xcode tools has an older one that can't open the picture of the hand.

## What's rough

- The enemy's place on the screen is a guess. It slides as you turn instead of being worked out from its position in the maze.
- You can't shoot. The hand is just a picture.

I've left the code as it was. The hand comes from *DOOM* by id Software and isn't mine.
