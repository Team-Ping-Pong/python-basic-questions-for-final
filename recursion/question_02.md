# Question 2 — Recursive Measuring Ruler

**Difficulty:** Medium  
**Recommended time:** 16 minutes

## Problem Description

A program generates a measuring ruler using recursive interval division.

The ruler contains vertical ticks of different heights. Its appearance depends on an integer called `depth`.

The program follows these rules:

- The ruler starts at position 0 and ends at position 2 raised to the power of `depth`.
- The two endpoint ticks have a height of `depth + 1`.
- For every interval:
  - A tick is placed at its midpoint with a height equal to the current recursion level.
  - The left and right subintervals are processed recursively with the level decreased by one.
  - No additional tick is created when the recursion level reaches zero.
- The generated ticks must be stored in increasing order of position.
- Each tick is represented by a tuple containing its position and height.
- The program displays the completed ruler using vertical bars.

The input depth is between 1 and 4.

**Fill in the blanks:** Complete the five missing lines.

### Sample input

```text
3
```

### Expected output

```text
 |                       |
 |           |           |
 |     |     |     |     |
 |  |  |  |  |  |  |  |  |
 0  1  2  3  4  5  6  7  8
```

## Incomplete Program

```python
def build_ticks(start, end, level, ticks):
    # __________ (1) __________
        return

    # __________ (2) __________

    # __________ (3) __________

    # __________ (4) __________

    # __________ (5) __________


def create_ruler(depth):
    end = 2 ** depth

    ticks = [(0, depth + 1)]

    build_ticks(0, end, depth, ticks)

    ticks.append((end, depth + 1))

    return ticks


def print_ruler(ticks, max_height):
    for row in range(max_height, 0, -1):
        line = ""

        for position, tick_height in ticks:
            if tick_height >= row:
                line += " | "
            else:
                line += "   "

        print(line.rstrip())

    labels = ""

    for position, tick_height in ticks:
        labels += f"{position:^3}"

    print(labels.rstrip())


def main():
    depth = int(input())

    ticks = create_ruler(depth)

    print_ruler(ticks, depth + 1)


if __name__ == "__main__":
    main()
```

## Answer Key

<details>
<summary>Show answer key and explanations</summary>

### Blank (1)

```python
if level == 0:
```

The recursion stops when there are no more levels to process.

### Blank (2)

```python
midpoint = (start + end) // 2
```

The midpoint divides the current interval into two equal integer intervals.

### Blank (3)

```python
build_ticks(start, midpoint, level - 1, ticks)
```

Process the left interval first so that smaller positions are appended before the current midpoint.

### Blank (4)

```python
ticks.append((midpoint, level))
```

Store the current midpoint and its tick height after the left interval has been processed.

### Blank (5)

```python
build_ticks(midpoint, end, level - 1, ticks)
```

Process the right interval last. The same list is passed to every call, and the left–midpoint–right order ensures increasing positions without sorting.

Equivalent implementations that preserve the required recursive behavior are also valid.

</details>
