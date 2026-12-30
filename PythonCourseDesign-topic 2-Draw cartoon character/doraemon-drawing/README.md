# Doraemon Drawing (Python Turtle)

## About the project

A course exercise that draws Doraemon with the `turtle` module, practising coordinates, arcs, filling and functions.

## Features

- One function for each main part of the figure
- Coloured shapes
- The picture appears almost instantly
- A signature written under the drawing

## Project structure

```
doraemon-drawing/
├── README.md
└── doraemon.py
```

## Requirements and installation

Python 3.8 or later. 

`turtle` comes with the standard Python installer, so there is nothing else to install.

## How to launch

Open a terminal in this folder and run:

```bash
python doraemon.py
```

In VS Code, you can also open `doraemon.py` and press **Run**. 

## How it works

1. The window is set up with a light grey background and pen size 3.
2. `tracer(0)` turns off animation so everything is drawn off screen.
3. `Doraemon()` calls `head()`, `scarf()`, `face()`, `nose()`, `mouth()` and `beard()`, then draws the body, hands, feet, pocket and bell, and finally `black_eyes()`.
4. `update()` shows the result and `mainloop()` keeps the window open.

Key commands: `my_goto(x, y)` moves without drawing, `seth()` sets the direction, `circle()` draws arcs, and `begin_fill()` / `end_fill()` colour shapes. In `eyes()`, a loop changes the step length to make an oval. Later shapes cover earlier ones, so the order matters.

## Customisation

| To change | Edit |
|---|---|
| Body colour | `'#00a0de'` |
| Scarf and nose colour | `'#e70010'` |
| Line thickness | `pensize(3)` |
| Watch it being drawn | Replace `tracer(0)` with `speed(9)` (the eyes will draw too) |
| Signature | The `write()` line |

## Troubleshooting

| Problem | Solution |
|---|---|
| Window closes or does not appear | Save the file, run it from a terminal and read any error message |
| Picture is cut off | Make the window larger or reduce your display scaling |
