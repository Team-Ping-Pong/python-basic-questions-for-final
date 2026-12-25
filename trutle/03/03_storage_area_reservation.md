# Question 3 – Storage Area Reservation System

**Difficulty:** Medium  
**Type:** Find the errors  
**Suggested time:** 20 minutes

## Problem

A warehouse uses a graphical system to display its storage compartments.

Each compartment is represented by a rectangle. The compartments are organized into rows and columns, with equal horizontal and vertical gaps between neighboring compartments.

The following rules must be satisfied:

- Each rectangle must have the specified width and height.
- The first compartment is drawn at `(left, top)`, which represents its top-left corner.
- Column numbers increase from left to right.
- Row numbers increase from top to bottom.
- Reserved compartments contain a red X connecting their opposite corners.
- Free compartments contain a green dot at their center.
- No unwanted lines must be drawn between compartments or individual shapes.

**Identify and mark all erroneous lines in the following program. You are not required to correct them.** Errors may include incorrect calculations, logical errors, invalid function arguments or incorrect use of Turtle methods. The number of errors is not provided.

## Expected output

![Two rows of warehouse compartments marked with red Xs or green dots](expected.png)

## Code

```python
import turtle


def move_to(t, x, y):
    t.down()
    t.goto(x, y)
    t.down()


def draw_rectangle(t, x, y, width, height):
    t.pencolor("black")
    move_to(t, x, y)

    t.setheading(0)

    for i in range(1):
        t.forward(width)
        t.right(90)
        t.forward(height)
        t.right(90)


def mark_reserved(t, x, y, width, height):
    t.pencolor("red")

    move_to(t, x, y)
    t.goto(x + width, y - height)

    move_to(t, x + width, y)
    t.goto(x, y + height)


def mark_free(t, x, y, width, height):
    t.up()

    t.goto(x + width / 2, y - height / 2)
    t.dot("green", 10)


def draw_compartment(t, x, y, width, height, status):
    draw_rectangle(t, x, y, width, height)

    if status == "reserved":
        mark_reserved(t, x, y, width, height)
    else:
        mark_free(t, x, y, width, height)


def draw_warehouse(t, left, top, width,
                   height, gap, reservations):

    rows = len(reservations)
    columns = len(reservations[0])

    for row in range(rows):
        for col in range(columns):

            x = left + row * (width + gap)
            y = top - row * (height + gap)

            status = reservations[row][col]

            draw_compartment(
                t, x, y, width, height, status
            )


def main():
    t = turtle.Turtle()
    t.hideturtle()

    reservations = [
        ["free", "reserved", "free"],
        ["reserved", "free", "reserved"]
    ]

    draw_warehouse(
        t, -180, 100, 100, 70, 20, reservations
    )

    turtle.done()


main()
```

## Answer key

<details>
<summary>Show answers (spoilers)</summary>

**1. `move_to()`**

Mark: `t.down()`

Correction: `t.up()`

The first pen command should lift the pen before moving.

**2. `draw_rectangle()`**

Mark: `for i in range(1):`

Correction: `for i in range(2):`

Each loop draws two sides; four sides require two iterations.

**3. `mark_reserved()`**

Mark: `t.goto(x, y + height)`

Correction: `t.goto(x, y - height)`

The bottom-left corner is below the top-left corner.

**4. `mark_free()`**

Mark: `t.dot("green", 10)`

Correction: `t.dot(10, "green")`

The diameter must precede the color.

**5. `draw_warehouse()`**

Mark: `x = left + row * (width + gap)`

Correction: `x = left + col * (width + gap)`

Horizontal position must depend on the column index.

</details>
