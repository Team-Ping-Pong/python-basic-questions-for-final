# Question 3 — Recursive Tile Mosaic

**Difficulty:** Medium  
**Recommended time:** 18 minutes

## Problem Description

A graphic designer wants to generate a decorative mosaic using Python's `turtle` module.

The mosaic is created inside a square region with a specified bottom-left position, side length and recursion depth.

The following rules must be followed:

- If the recursion depth is zero, draw a filled square covering the entire current region.
- Otherwise, divide the current region into nine equally sized square regions, forming a 3 × 3 grid.
- Draw a filled square in the central region.
- Apply the same mosaic algorithm recursively to the four corner regions.
- Leave the four remaining regions empty.
- Decrease the recursion depth by one in every recursive call.

The program must also calculate the total number of filled squares recursively without using the turtle object for counting.

Assume that the input depth is between 0 and 4.

**Fill in the blanks:** Complete the five missing lines.

### Sample input

```text
2
```

### Expected console output

```text
Total squares: 21
```

### Expected graphical output

![Recursive tile mosaics at depths 0, 1 and 2](images/recursive_mosaic.png)

*Depth 0: 1 square; depth 1: 5 squares; depth 2: 21 squares.*

## Incomplete Program

```python
import turtle


def draw_square(t, x, y, side, color):
    t.penup()
    t.goto(x, y)
    t.setheading(0)
    t.pendown()

    t.fillcolor(color)
    t.begin_fill()

    for _ in range(4):
        t.forward(side)
        t.left(90)

    t.end_fill()


def draw_mosaic(t, x, y, side, depth):
    if depth == 0:
        # __________ (1) __________
        return

    # __________ (2) __________

    # Draw the central square.
    # __________ (3) __________

    # Process the four corner regions.
    for dx in (0, 2):
        for dy in (0, 2):
            # __________ (4) __________


def count_squares(depth):
    if depth == 0:
        return 1

    # __________ (5) __________


def main():
    depth = int(input())

    screen = turtle.Screen()
    screen.setup(620, 620)
    screen.bgcolor("white")
    screen.tracer(0)

    t = turtle.Turtle()
    t.speed(0)
    t.hideturtle()

    side = 540

    draw_mosaic(t, -side / 2, -side / 2, side, depth)

    print("Total squares:", count_squares(depth))

    screen.update()
    screen.exitonclick()


if __name__ == "__main__":
    main()
```

## Answer Key

<details>
<summary>Show answer key and explanations</summary>

### Blank (1)

```python
draw_square(t, x, y, side, "navy")
```

At depth zero, the entire current region is filled, and the function returns without making further recursive calls.

### Blank (2)

```python
small = side / 3
```

A 3 × 3 subdivision means that each smaller region has one third of the original side length.

### Blank (3)

```python
draw_square(t, x + small, y + small, small, "navy")
```

The central region is one small square to the right and one small square above the bottom-left corner.

### Blank (4)

```python
draw_mosaic(t, x + dx * small, y + dy * small, small, depth - 1)
```

The nested loops select the four corner offsets: (0, 0), (0, 2), (2, 0), and (2, 2). Each call receives the smaller size and reduced depth.

### Blank (5)

```python
return 1 + 4 * count_squares(depth - 1)
```

Every non-base call draws one central square and generates four smaller mosaics. The base case returns one filled square. This gives 1, 5, and 21 squares at depths 0, 1, and 2 respectively.

Equivalent implementations that preserve the required recursive behavior are also valid.

</details>
