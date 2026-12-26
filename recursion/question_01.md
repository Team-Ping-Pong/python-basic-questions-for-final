# Question 1 — Cargo Tracking Codes

**Difficulty:** Easy  
**Recommended time:** 12 minutes

## Problem Description

A cargo company uses positive integer tracking codes to identify packages. The company wants to analyze these codes and determine which packages require priority processing.

For each tracking code, the program must:

- Calculate the sum of its digits recursively.
- Count how many times a specified target digit appears in the code recursively.
- Mark the package as `PRIORITY` if its digit sum is divisible by 3 and it contains at least one occurrence of the target digit.
- Otherwise, mark it as `NORMAL`.
- Display the total number of priority packages.

The first input line contains a sequence of positive integers. The second line contains a target digit between 0 and 9.

**Fill in the blanks:** Complete the five missing lines.

### Sample input

```text
150 505 999 2751
5
```

### Expected output

```text
150: sum=6, matches=1, PRIORITY
505: sum=10, matches=2, NORMAL
999: sum=27, matches=0, NORMAL
2751: sum=15, matches=1, PRIORITY
Priority codes: 2
```

## Incomplete Program

```python
def digit_sum(number):
    if number < 10:
        # __________ (1) __________

    # __________ (2) __________


def count_digit(number, target):
    if number < 10:
        # __________ (3) __________

    current = 1 if number % 10 == target else 0

    # __________ (4) __________


def inspect_code(code, target):
    total = digit_sum(code)

    # __________ (5) __________

    priority = total % 3 == 0 and matches > 0

    return total, matches, priority


def print_code_report(codes, target):
    priority_count = 0

    for code in codes:
        total, matches, priority = inspect_code(code, target)

        status = "PRIORITY" if priority else "NORMAL"

        print(f"{code}: sum={total}, matches={matches}, {status}")

        if priority:
            priority_count += 1

    print("Priority codes:", priority_count)


def main():
    codes = list(map(int, input().split()))
    target = int(input())

    print_code_report(codes, target)


if __name__ == "__main__":
    main()
```

## Answer Key

<details>
<summary>Show answer key and explanations</summary>

### Blank (1)

```python
return number
```

A single-digit integer is the base case: its digit sum is the integer itself.

### Blank (2)

```python
return number % 10 + digit_sum(number // 10)
```

The remainder gives the last digit, while integer division removes it. The recursive call calculates the sum of all remaining digits.

### Blank (3)

```python
return 1 if number == target else 0
```

At the base case, the only remaining digit contributes either one match or zero matches.

### Blank (4)

```python
return current + count_digit(number // 10, target)
```

Add the current digit's contribution to the result for the remaining digits.

### Blank (5)

```python
matches = count_digit(code, target)
```

The priority condition requires the number of target-digit occurrences.

Equivalent implementations that preserve the required recursive behavior are also valid.

</details>
