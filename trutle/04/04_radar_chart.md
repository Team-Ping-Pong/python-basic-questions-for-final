# Question 4 – Radar Chart

**Difficulty:** Hard  
**Type:** Fill in the blanks  
**Suggested time:** 25 minutes

## Problem

A robot evaluation system uses a radar chart to visualize the performance of a robot in six different categories:

- Speed
- Accuracy
- Stability
- Efficiency
- Range
- Reliability

Each category has a score between 0 and 100.

The program must draw a radar chart according to the following requirements:

1. The chart consists of equally spaced axes extending outward from a common center.
2. The first axis points vertically upward. The remaining axes are arranged clockwise.
3. The background consists of four concentric polygons representing scores of 25, 50, 75 and 100.
4. Each performance score determines the distance of a point from the center along its corresponding axis.
5. Consecutive performance points must be connected using blue lines. The final point must also be connected to the first point.
6. Performance points with scores greater than or equal to 75 must have green dots. All other performance points must have red dots.
7. The program should also work with a different number of categories without changing its functions.
8. Category labels are not required.

**Given information:**

A point at distance `r` from a center `(cx, cy)` and angle `theta` can be calculated as follows:

- `x = cx + r * cos(theta)`
- `y = cy + r * sin(theta)`

The functions `math.cos()` and `math.sin()` accept angles in radians. The function `math.radians()` converts degrees to radians.

An angle of 0 degrees points to the right, and angles increase counterclockwise.

**Complete the five missing lines in the program.**

## Expected output

![Six-axis radar chart with a blue outline and red and green score markers](expected.png)

## Code

```python
import turtle
import math


def move_to(t, x, y):
    t.up()
    t.goto(x, y)
    t.down()


def get_point(cx, cy, radius, index, count):
    angle_step = 360 / count

    # __________ (1) __________

    angle = math.radians(angle)

    x = cx + radius * math.cos(angle)
    y = cy + radius * math.sin(angle)

    return x, y


def get_polygon_points(cx, cy, radius, count):
    points = []

    for i in range(count):
        point = get_point(cx, cy, radius, i, count)
        points.append(point)

    return points


def draw_polygon(t, points, color):
    t.pencolor(color)

    for i in range(len(points)):
        x1, y1 = points[i]

        # __________ (2) __________

        move_to(t, x1, y1)
        t.goto(x2, y2)


def draw_grid(t, cx, cy, max_radius, count):
    for level in [25, 50, 75, 100]:

        # __________ (3) __________

        points = get_polygon_points(
            cx, cy, radius, count
        )

        draw_polygon(t, points, "lightgray")


def draw_axes(t, cx, cy, max_radius, count):
    t.pencolor("gray")

    for i in range(count):
        x, y = get_point(cx, cy, max_radius, i, count)

        move_to(t, cx, cy)
        t.goto(x, y)


def calculate_performance_points(cx, cy,
                                 max_radius, scores):
    count = len(scores)
    points = []

    for i in range(count):

        # __________ (4) __________

        point = get_point(
            cx, cy, distance, i, count
        )

        points.append(point)

    return points


def draw_performance(t, cx, cy, max_radius, scores):
    points = calculate_performance_points(
        cx, cy, max_radius, scores
    )

    draw_polygon(t, points, "blue")

    t.up()

    for i in range(len(points)):
        x, y = points[i]
        t.goto(x, y)

        # __________ (5) __________

        t.dot(9, color)


def main():
    t = turtle.Turtle()
    t.hideturtle()

    scores = [80, 65, 90, 45, 70, 85]

    cx = 0
    cy = 0
    max_radius = 160

    draw_grid(t, cx, cy, max_radius, len(scores))
    draw_axes(t, cx, cy, max_radius, len(scores))

    draw_performance(t, cx, cy, max_radius, scores)

    turtle.done()


main()
```

## Answer key

<details>
<summary>Show answers (spoilers)</summary>

**1.**

```python
angle = 90 - index * angle_step
```

Start at 90 degrees and move clockwise.

**2.**

```python
x2, y2 = points[(i + 1) % len(points)]
```

Modulo wraps the last index back to zero, closing the polygon.

**3.**

```python
radius = max_radius * level / 100
```

Scale the grid radius by the percentage.

**4.**

```python
distance = max_radius * scores[i] / 100
```

Scale the distance by the current score.

**5.**

```python
color = "green" if scores[i] >= 75 else "red"
```

Select the marker color according to its score.

</details>
