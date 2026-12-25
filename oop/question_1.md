# Question 1 — Delivery Management System

**Difficulty:** Easy  
**Suggested time:** 15 minutes

A delivery company provides three different delivery services: normal, express and fragile delivery.

Each delivery has a customer name and a delivery distance in kilometers. The company calculates delivery fees according to the following rules:

- **Normal delivery:** 30 TL plus 2 TL per kilometer.
- **Express delivery:** The normal delivery fee plus 20 TL.
- **Fragile delivery:** The normal delivery fee plus 8 TL for each fragile box.

All delivery objects must inherit the common behavior of the `Delivery` class. The program must calculate fees polymorphically and display each customer's fee, followed by the total delivery fee.

Complete the five missing lines.

### Example input

```text
4
normal Ada 10
express Ben 5
fragile Eva 8 3
normal Leo 0
```

### Expected output

```text
Ada 50
Ben 60
Eva 70
Leo 30
Total: 210
```

### Program

```python
class Delivery:
    def __init__(self, name, distance):
        self.name = name
        self.distance = distance

    def calculate_fee(self):
        # __________ (1) __________

class ExpressDelivery(Delivery):
    def calculate_fee(self):
        # __________ (2) __________

class FragileDelivery(Delivery):
    def __init__(self, name, distance, boxes):
        # __________ (3) __________
        self.boxes = boxes

    def calculate_fee(self):
        return super().calculate_fee() + 8 * self.boxes

def create_delivery(parts):
    kind = parts[0]
    name = parts[1]
    distance = int(parts[2])

    if kind == "normal":
        return Delivery(name, distance)
    elif kind == "express":
        return ExpressDelivery(name, distance)
    else:
        boxes = int(parts[3])
        # __________ (4) __________

def print_report(deliveries):
    total = 0
    for delivery in deliveries:
        fee = delivery.calculate_fee()
        print(delivery.name, fee)
        # __________ (5) __________
    print("Total:", total)

def main():
    n = int(input())
    deliveries = []
    for i in range(n):
        parts = input().split()
        delivery = create_delivery(parts)
        deliveries.append(delivery)
    print_report(deliveries)

main()
```

<details>
<summary>Answer key with explanations</summary>

1. `return 30 + 2 * self.distance` — Calculates the normal fee.
2. `return super().calculate_fee() + 20` — Adds the express charge to the inherited fee.
3. `super().__init__(name, distance)` — Initializes inherited attributes.
4. `return FragileDelivery(name, distance, boxes)` — Creates the appropriate object.
5. `total += fee` — Accumulates the fees.

</details>
