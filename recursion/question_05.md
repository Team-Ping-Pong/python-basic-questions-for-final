# Question 5 — Exact Cargo Loading

**Difficulty:** Hard  
**Recommended time:** 27 minutes

## Problem Description

A cargo vehicle must carry packages whose combined weight is exactly equal to a specified target weight.

Each package has a positive integer weight. The program must recursively examine possible package selections and determine:

1. The total number of different selections that reach the target weight exactly.
2. A valid selection containing the smallest possible number of packages.

The following rules apply:

- Each package can be selected at most once.
- Packages are identified by their zero-based indices.
- Packages with equal weights are considered different if their indices are different.
- The order in which packages are selected does not create a new selection.
- If multiple optimal selections contain the same number of packages, prefer the selection containing the earliest differing index.
- A target weight of zero can be achieved by selecting no packages.
- If no valid selection exists, the program must display `No valid selection.`

The function `best_selection()` must return a list of selected package indices if a valid selection exists, or `None` otherwise.

The program must use recursion to explore both possibilities for each package: selecting it and skipping it.

**Fill in the blanks:** Complete the five missing lines.

### Example

Available packages: 2, 4, 6, 3, 3 kg. Target weight: 6 kg.

| Valid selection | Number of packages |
| --- | ---: |
| 2 + 4 kg | 2 |
| 6 kg | 1 (optimal) |
| 3 + 3 kg | 2 |

### Sample input 1

```text
2 4 6 3 3
6
```

### Expected output 1

```text
Valid selections: 3
Minimum packages: 1
Selected indices: [2]
Selected weights: [6]
Total weight: 6
```

### Sample input 2

```text
2 2 3 3
5
```

### Expected output 2

```text
Valid selections: 4
Minimum packages: 2
Selected indices: [0, 2]
Selected weights: [2, 3]
Total weight: 5
```

### Sample input 3

```text
2 4 8
5
```

### Expected output 3

```text
Valid selections: 0
No valid selection.
```

## Incomplete Program

```python
def count_ways(weights, index, remaining):
    if remaining == 0:
        return 1

    if remaining < 0 or index == len(weights):
        return 0

    # __________ (1) __________


def choose_better(take, skip):
    if take is None:
        return skip

    if skip is None:
        return take

    if len(take) <= len(skip):
        return take

    return skip


def best_selection(weights, index, remaining):
    if remaining == 0:
        # __________ (2) __________

    if remaining < 0 or index == len(weights):
        return None

    # Explore the possibility of skipping the current package.
    # __________ (3) __________

    # Explore the possibility of taking the current package.
    # __________ (4) __________

    take = None

    if tail is not None:
        # __________ (5) __________

    return choose_better(take, skip)


def display_result(weights, target):
    total_ways = count_ways(weights, 0, target)
    selection = best_selection(weights, 0, target)

    print("Valid selections:", total_ways)

    if selection is None:
        print("No valid selection.")
        return

    selected_weights = []

    for index in selection:
        selected_weights.append(weights[index])

    print("Minimum packages:", len(selection))
    print("Selected indices:", selection)
    print("Selected weights:", selected_weights)
    print("Total weight:", sum(selected_weights))


def main():
    weights = list(map(int, input().split()))
    target = int(input())

    display_result(weights, target)


if __name__ == "__main__":
    main()
```

## Answer Key

<details>
<summary>Show answer key and explanations</summary>

### Blank (1)

```python
return count_ways(weights, index + 1, remaining) + count_ways(weights, index + 1, remaining - weights[index])
```

The two recursive branches count all selections that skip the current package and all selections that take it. Their counts are added. Both branches advance the index so a package cannot be reused.

### Blank (2)

```python
return []
```

A remaining weight of zero represents success. No additional packages are needed, so an empty list is returned. This is different from `None`, which represents failure.

### Blank (3)

```python
skip = best_selection(weights, index + 1, remaining)
```

When the package is skipped, the index advances but the remaining target does not change.

### Blank (4)

```python
tail = best_selection(weights, index + 1, remaining - weights[index])
```

When the package is selected, the remaining target decreases by its weight and the next recursive call starts at the following index.

### Blank (5)

```python
take = [index] + tail
```

If the recursive call succeeds, prepend the current index to its valid selection. If the call returns `None`, the take branch remains invalid.

The existing `choose_better()` function rejects impossible selections, prefers the shorter valid list, and favors the take branch when lengths are equal. The take branch contains the current index, which is earlier than every index in the skip branch. This implements the specified tie-breaking rule.

Equivalent implementations that preserve the required recursive behavior are also valid.

</details>
