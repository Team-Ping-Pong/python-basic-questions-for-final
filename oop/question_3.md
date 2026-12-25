# Question 3 — Employee Payroll System

**Difficulty:** Medium  
**Suggested time:** 25 minutes

A company employs three different types of employees. The salary calculation depends on the employee type.

- **Fixed:** Receives a fixed salary.
- **Hourly:** Receives an hourly payment for the first 40 hours and 1.5 times the hourly rate for additional hours.
- **Commission:** Receives a fixed salary plus a percentage of their total sales.

For example, an hourly employee who works 45 hours at a rate of 10 receives `40 × 10 + 5 × 10 × 1.5 = 475`.

The input records follow these formats:

```text
fixed name base_pay
hourly name hourly_rate hours
commission name base_pay sales commission_rate
```

The commission rate is given as a percentage. For example, a rate of 8 represents 8%.

The program must store all employees in a single payroll object, calculate their salaries polymorphically, and display the individual salaries and the company's total payroll expense.

**Identify all erroneous lines in the following program. Do not rewrite or correct the program.**

### Example input

```text
4
fixed Alex 500
hourly Mia 10 45
commission Sam 300 1000 8
hourly Lee 12 30
```

### Expected output

```text
Alex 500.00
Mia 475.00
Sam 380.00
Lee 360.00
Total: 1715.00
```

### Program

```python
class Employee:
    def __init__(self, name, base_pay):
        self.name = name
        self.base_pay = base_pay

    def calculate_pay(self):
        return self.base_pay

class HourlyEmployee(Employee):
    def __init__(self, name, rate, hours):
        super().__init__(name)
        self.rate = rate
        self.hours = hours

    def calculate_pay(self):
        if self.hours > 40:
            return self.hours * self.rate
        regular = 40 * self.rate
        overtime = (self.hours - 40) * self.rate * 1.5
        return regular + overtime

class CommissionEmployee(Employee):
    def __init__(self, name, base_pay, sales, rate):
        super().__init__(name, base_pay)
        self.sales = sales
        self.rate = rate

    def calculate_pay(self):
        return super().calculate_pay() + self.sales + self.rate / 100

class Payroll:
    def __init__(self):
        self.employees = []

    def add(self, employee):
        self.employees.append(employee)

    def total_pay(self):
        total = 0
        for employee in self.employees:
            total = employee.calculate_pay()
        return total

    def print_report(self):
        for employee in self.employees:
            print(employee.name, f"{employee.calculate_pay:.2f}")
        print("Total:", f"{self.total_pay():.2f}")

def main():
    payroll = Payroll()
    n = int(input())
    for i in range(n):
        parts = input().split()
        kind, name = parts[:2]
        if kind == "fixed":
            employee = Employee(name, float(parts[2]))
        elif kind == "hourly":
            employee = HourlyEmployee(name, float(parts[2]), int(parts[3]))
        else:
            employee = CommissionEmployee(
                name, float(parts[2]), float(parts[3]), float(parts[4])
            )
        payroll.add(employee)
    payroll.print_report()

main()
```

<details>
<summary>Answer key with explanations</summary>

1. `super().__init__(name)` — The parent constructor also requires `base_pay`; use `super().__init__(name, 0)`.
2. `if self.hours > 40:` — The simple calculation applies at 40 hours or fewer; use `if self.hours <= 40:`.
3. `return super().calculate_pay() + self.sales + self.rate / 100` — Commission is a percentage of sales; use `return super().calculate_pay() + self.sales * self.rate / 100`.
4. `total = employee.calculate_pay()` — This replaces the running total; use `total += employee.calculate_pay()`.
5. `print(employee.name, f"{employee.calculate_pay:.2f}")` — This formats the method itself instead of calling it; use `print(employee.name, f"{employee.calculate_pay():.2f}")`.

</details>
