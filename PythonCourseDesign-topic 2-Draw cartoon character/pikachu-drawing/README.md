# Pikachu Drawing (Python Turtle)

## About the project

A course exercise that draws Pikachu with the `turtle` module, using a class to group the drawing methods.

## Features

- Object-oriented structure with a `Pikachu` class
- Separate methods for the eyes, mouth, cheeks, ears, cap and body
- Animated drawing

## Project structure

```
pikachu-drawing/
├── README.md
└── draw-pikachu.py
```

## Requirements and installation

Python 3.8 or later. 

`turtle` comes with the standard Python installer, so there is nothing else to install.

## How to launch

Open a terminal in this folder and run:

```bash
python draw-pikachu.py
```

In VS Code, you can also open `draw-pikachu.py` and press **Run**. 

## How it works

1. `main()` sets up the window, creates a `Pikachu` object and calls `start()`.
2. `start()` calls `body()`, which draws the outline and tail and then calls the other methods.
3. `noTrace_goto()` moves the pen without leaving a line.
4. `cheek_shape()` is shared by both cheeks and changes the step length in a loop to make the shape.
5. `mouth()` records points in two lists and reuses them to draw the tongue.

## Customisation

| To change | Edit |
|---|---|
| Drawing speed | `t.speed(9)` |
| Line thickness | `t.pensize(3)` |
| Body colour | `'#F6D02F'` |
| Cheek colour | `'#DD4D28'` |

## Troubleshooting

| Problem | Solution |
|---|---|
| Window closes or does not appear | Save the file, run it from a terminal and read any error message |
| A line or shape looks misplaced | Adjust the numbers in that method; some were reconstructed from a damaged copy of the code |


