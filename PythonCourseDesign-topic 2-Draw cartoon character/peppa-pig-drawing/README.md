# Peppa Pig Drawing (Python Turtle)

## About the project

A course exercise that draws Peppa Pig step by step with the `turtle` module.

## Features

- A separate function for each body part
- You can watch the drawing being made
- Comments in Chinese explaining the main commands

## Project structure

```
peppa-pig-drawing/
├── README.md
└── draw-peppa-pig.py
```

## Requirements and installation

Python 3.8 or later. 

`turtle` comes with the standard Python installer, so there is nothing else to install.

## How to launch

Open a terminal in this folder and run:

```bash
python draw-peppa-pig.py
```

In VS Code, you can also open `draw-peppa-pig.py` and press **Run**. 

## How it works

1. `setting()` sets the pen, the 255 colour mode, the window size (840×500) and the speed.
2. `main()` calls `nose`, `head`, `ears`, `eyes`, `cheek`, `mouth`, `body`, `hands`, `foot` and `tail` in that order.
3. Each function moves to its starting point or moves relative to the previous position, then draws arcs with `circle()`.
4. `done()` keeps the window open.

`penup()` moves without drawing, `setheading()` sets the direction, and `begin_fill()` / `end_fill()` colour a shape. Some parts start where the previous one ended, so changing the order will move them.

## Customisation

| To change | Edit |
|---|---|
| Drawing speed | `speed(10)` |
| Window size | `setup(840,500)` |
| Body colour | `color("red",(255,99,71))` in `body()` |
| Line thickness | `pensize(4)` |

## Troubleshooting

| Problem | Solution |
|---|---|
| Window closes or does not appear | Save the file, run it from a terminal and read any error message |
| Parts are out of place | Keep the original order of calls in `main()` |

