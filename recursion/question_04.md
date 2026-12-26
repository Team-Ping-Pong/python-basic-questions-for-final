# Question 4 — Sensor Reading Analysis

**Difficulty:** Medium  
**Recommended time:** 17 minutes

## Problem Description

An environmental monitoring system stores sensor readings as a list of integers. The system analyzes these readings using recursive functions.

The program must calculate:

- The number of readings strictly greater than a specified limit.
- The index of the first reading greater than the limit, or `-1` if no such reading exists.
- The maximum reading in the list.
- The total excess above the limit.

The excess of an individual reading is calculated as `max(0, reading - limit)`.

For example, if the limit is 10 and the reading is 14, its excess is 4.

All indices are zero-based. The input list contains at least one integer.

**Find the errors:** The following program contains intentional errors. Identify the incorrect lines without rewriting or correcting them.

### Sample input

```text
3 9 7 12 7 4
7
```

### Expected output

```text
Readings above limit: 2
First index above limit: 1
Maximum reading: 12
Total excess: 7
```

## Program

```python
def count_above(values, limit, index=0):
    if index >= len(values):
        return 0

    current = 1 if values[index] >= limit else 0

    return current + count_above(values, limit, index + 1)


def first_above(values, limit, index=0):
    if index >= len(values):
        return -1

    if values[index] > limit:
        return index

    return first_above(values, limit, index + 2)


def max_reading(values, index=0):
    if index == len(values) - 1:
        return values[index]

    rest = max_reading(values, index + 1)

    return min(values[index], rest)


def total_excess(values, limit, index=0):
    if index >= len(values):
        return 0

    excess = max(0, values[index] - limit)

    return excess + total_excess(values, index + 1, limit)


def display_report(values, limit):
    count = count_above(values, limit)
    first = first_above(values, limit)
    maximum = max_reading(values)
    excess = total_excess(values, limit)

    print("Readings above limit:", count)
    print("First index above limit:", first)
    print("Maximum reading:", maximum)
    print("Total excess:", excess)


def main():
    values = list(map(int, input().split()))
    limit = int(input())

    display_report(values, limit)


if __name__ == "__main__":
    main()
```

## Answer Key

<details>
<summary>Show answer key and explanations</summary>

The following lines are incorrect. Corrections are provided for study purposes, although the exam only asks students to identify the erroneous lines.

### Error in count_above()

**Incorrect:**

```python
current = 1 if values[index] >= limit else 0
```

**Correct:**

```python
current = 1 if values[index] > limit else 0
```

The requirement is strictly greater than the limit. The original comparison also counts readings equal to the limit.

### Error in first_above()

**Incorrect:**

```python
return first_above(values, limit, index + 2)
```

**Correct:**

```python
return first_above(values, limit, index + 1)
```

The recursive call skips an element when the index increases by two. This can miss the first qualifying reading.

### Error in max_reading()

**Incorrect:**

```python
return min(values[index], rest)
```

**Correct:**

```python
return max(values[index], rest)
```

The function must compare the current reading with the maximum of the remaining readings, not calculate the minimum.

### Error in total_excess()

**Incorrect:**

```python
return excess + total_excess(values, index + 1, limit)
```

**Correct:**

```python
return excess + total_excess(values, limit, index + 1)
```

The second parameter is the unchanged limit, and the third parameter is the next index. The original call swaps the arguments, changing the threshold and disrupting traversal.

</details>
