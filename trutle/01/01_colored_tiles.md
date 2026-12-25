# Question 1 – Colored Tiles

**Difficulty:** Easy  
**Type:** Fill in the blanks  
**Suggested time:** 10 minutes

## Problem

The following program draws a horizontal row of square tiles using the Turtle graphics library.

Each tile consists of:

- A black square with a given side length.
- A straight diagonal line from its bottom-left corner to its top-right corner.
- A colored dot at the center of the square.

The distance between two consecutive squares is specified by the `gap` parameter. The program must not draw unwanted lines while moving from one tile to another.

**Complete the five missing lines in the program.**

## Expected output

![Four square tiles with diagonal lines and colored dots at their centers](expected.png)

## Code

```python
import turtle


def move_to(t, x, y):
    # __________ (1) __________
    t.goto(x, y)
    t.down()


def draw_square(t, x, y, side):
    move_to(t, x, y)
    t.setheading(0)

    for i in range(4):
        # __________ (2) __________
        t.left(90)


def draw_diagonal(t, x, y, side):
    move_to(t, x, y)

    # __________ (3) __________


def draw_tile(t, x, y, side, color):
    t.pencolor("black")

    draw_square(t, x, y, side)
    draw_diagonal(t, x, y, side)

    t.up()

    # __________ (4) __________

    t.dot(side / 5, color)


def draw_row(t, x, y, side, gap, colors):
    for color in colors:
        draw_tile(t, x, y, side, color)

        # __________ (5) __________


def main():
    t = turtle.Turtle()
    t.hideturtle()

    colors = ["red", "blue", "green", "yellow"]

    draw_row(t, -175, -35, 70, 20, colors)

    turtle.done()


main()
```

## Answer key

<details>
<summary>Show answers (spoilers)</summary>

**1.**

```python
t.up()
```

Lift the pen before moving to another position.

**2.**

```python
t.forward(side)
```

Draw one side of the square.

**3.**

```python
t.goto(x + side, y + side)
```

Move to the top-right corner while drawing the diagonal.

**4.**

```python
t.goto(x + side / 2, y + side / 2)
```

Move to the center with the pen raised.

**5.**

```python
x += side + gap
```

Advance to the next tile's bottom-left corner.

</details>
