# Question 4 — Warehouse Truck Loading System

**Difficulty:** Hard  
**Suggested time:** 30 minutes

A logistics company uses trucks with identical capacities to transport different types of packages.

Each package has a name and a weight. However, the space occupied by a package and its shipping fee depend on its type.

| Package type | Required capacity | Shipping fee |
|---|---|---|
| Normal | Weight | 5 × weight |
| Fragile | Weight + 2 | 5 × weight + 12 |
| Cold | 2 × weight | 8 × weight |

All package types must share a common parent class. Package-specific behavior must be implemented through method overriding.

### Truck assignment rules

Packages are processed in their original input order.

For each package:

1. Find all existing trucks that have enough remaining capacity.
2. Among these trucks, select the one with the **smallest remaining capacity**.
3. If multiple eligible trucks have the same remaining capacity, select the truck that was created first.
4. If no existing truck can accommodate the package, create a new truck.
5. Assign the package to the selected truck and update its used capacity.

Assume every package can fit inside an empty truck.

The first input line contains the capacity of each truck and the number of packages. Each following line contains the package type, name and weight.

The program must display each truck's number, used capacity and package names, followed by the total shipping fee of all packages.

Complete the five missing lines.

### Example input

```text
10 6
normal A 4
fragile B 5
normal C 3
cold D 2
fragile E 1
normal F 2
```

### Expected output

```text
Truck 1 10 A D F
Truck 2 10 B C
Truck 3 3 E
Total: 115
```

### Program

```python
class Package:
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def load_units(self):
        return self.weight

    def shipping_fee(self):
        return 5 * self.weight

class FragilePackage(Package):
    def load_units(self):
        return super().load_units() + 2

    def shipping_fee(self):
        return super().shipping_fee() + 12

class ColdPackage(Package):
    def load_units(self):
        # __________ (1) __________

    def shipping_fee(self):
        return super().shipping_fee() + 3 * self.weight

class Truck:
    def __init__(self, capacity):
        self.capacity = capacity
        self.used = 0
        self.packages = []

    def can_load(self, package):
        # __________ (2) __________

    def add_package(self, package):
        self.packages.append(package)
        # __________ (3) __________

    def total_fee(self):
        total = 0
        for package in self.packages:
            total += package.shipping_fee()
        return total

def assign_packages(packages, capacity):
    trucks = []
    for package in packages:
        selected = None
        for truck in trucks:
            if truck.can_load(package):
                # __________ (4) __________
                    selected = truck
        if selected is None:
            selected = Truck(capacity)
            trucks.append(selected)
        selected.add_package(package)

    return trucks

def create_package(parts):
    kind, name, w = parts
    weight = int(w)
    if kind == "fragile":
        return FragilePackage(name, weight)
    elif kind == "cold":
        return ColdPackage(name, weight)
    return Package(name, weight)

def print_report(trucks):
    total = 0
    for i in range(len(trucks)):
        truck = trucks[i]
        names = []
        for package in truck.packages:
            names.append(package.name)
        print("Truck", i + 1, truck.used, " ".join(names))
        # __________ (5) __________
    print("Total:", total)

def main():
    capacity, n = map(int, input().split())
    packages = []
    for i in range(n):
        packages.append(create_package(input().split()))
    trucks = assign_packages(packages, capacity)
    print_report(trucks)

main()
```

<details>
<summary>Answer key with explanations</summary>

1. `return 2 * super().load_units()` — Cold packages use twice their weight in capacity.
2. `return self.used + package.load_units() <= self.capacity` — Checks whether the package fits.
3. `self.used += package.load_units()` — Updates used capacity based on the package type.
4. `if selected is None or truck.capacity - truck.used < selected.capacity - selected.used:` — Selects the eligible truck with the least remaining capacity; strict comparison preserves the first truck on ties.
5. `total += truck.total_fee()` — Accumulates fees across trucks.

</details>
