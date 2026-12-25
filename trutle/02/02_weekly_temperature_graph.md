# Question 2 – Weekly Temperature Graph

**Difficulty:** Medium  
**Type:** Fill in the blanks  
**Suggested time:** 15 minutes

## Problem

A weather station records the temperature at noon for seven consecutive days. The following program visualizes these measurements as a line graph.

The graph must satisfy the following requirements:

- The bottom-left corner represents the origin of the graph.
- The horizontal axis represents the days.
- The vertical axis represents temperatures from 0 to `max_value`.
- The first and last measurements must be positioned at the left and right boundaries of the graph, respectively.
- Horizontal grid lines must be drawn every 5 degrees, including the maximum value (30 in this example).
- Consecutive measurements must be connected using blue lines.
- Each measurement must be represented by a red dot.
- Axis labels are not required.

**Complete the five missing lines in the program.**

## Expected output

![Weekly temperature graph with seven red data points connected by a blue line](exprected.png)

## Code

```python
import turtle


def move_to(t, x, y):
    t.up()
    t.goto(x, y)
    t.down()


def draw_axes(t, left, bottom, width, height):
    t.pencolor("black")

    move_to(t, left, bottom)
    t.goto(left + width, bottom)

    move_to(t, left, bottom)
    t.goto(left, bottom + height)


def get_y(value, bottom, height, max_value):
    # __________ (1) __________


def draw_grid(t, left, bottom, width, height, max_value):
    t.pencolor("lightgray")

    for value in range(5, max_value + 1, 5):
        y = get_y(value, bottom, height, max_value)

        move_to(t, left, y)

        # __________ (2) __________


def calculate_points(values, left, bottom,
                     width, height, max_value):

    points = []

    # __________ (3) __________

    for i in range(len(values)):
        x = left + i * x_step
        y = get_y(values[i], bottom, height, max_value)

        points.append((x, y))

    return points


def draw_line(t, points):
    t.pencolor("blue")

    # __________ (4) __________

    for i in range(1, len(points)):
        x, y = points[i]

        # __________ (5) __________


def draw_markers(t, points):
    t.up()

    for x, y in points:
        t.goto(x, y)
        t.dot(8, "red")


def main():
    t = turtle.Turtle()
    t.hideturtle()

    temperatures = [12, 18, 15, 24, 21, 27, 19]

    left = -210
    bottom = -150
    width = 420
    height = 300
    max_value = 30

    draw_grid(t, left, bottom, width, height, max_value)
    draw_axes(t, left, bottom, width, height)

    points = calculate_points(
        temperatures, left, bottom,
        width, height, max_value
    )

    draw_line(t, points)
    draw_markers(t, points)

    turtle.done()


main()
```

## Answer key

<details>
<summary>Show answers (spoilers)</summary>

**1.**

```python
return bottom + value / max_value * height
```

Convert a temperature to a vertical coordinate.

**2.**

```python
t.goto(left + width, y)
```

Draw the grid line to the right boundary.

**3.**

```python
x_step = width / (len(values) - 1)
```

Seven points occupy six equal intervals.

**4.**

```python
move_to(t, points[0][0], points[0][1])
```

Move to the first measurement without drawing an unwanted line, then lower the pen.

**5.**

```python
t.goto(x, y)
```

Connect the previous measurement to the next one.

</details>
