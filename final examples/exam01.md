---

# **COM1007 Computer Programming II**
## **FINAL EXAM (PRACTICE) - 2026-2027 FALL**
**Computer Engineering Department, Ankara University**\
*(Toplam: 100 Puan — Süre: 90 Dakika)*

---

### **(20P) Question 1: Recursion, Try-Except & Signal Filtering**
*(Konular: Hafta 6 Recursion & Try-Except + Hafta 1-4 Listeler)*

The Python program below reads integers from the user until `"done"` is entered (ignoring invalid non-integer inputs using exception handling) and stores them in a list called `readings`. Then, it uses a **recursive** function `analyze_peaks(data, index)` to count how many **local peaks** exist in the list and simultaneously calculates the sum of those peaks.

**Rules:**
1. A number at `index` is a **local peak** if it is strictly greater than both its left neighbor (`data[index - 1]`) and its right neighbor (`data[index + 1]`).
2. The first (`index == 0`) and last (`index == len(data) - 1`) elements cannot be peaks.
3. No loops (`for` or `while`) are allowed inside `analyze_peaks`. The function must return a tuple `(peak_count, peak_sum)`.
4. If the user enters a non-integer string (other than `"done"`), the program catches the `ValueError`, prints `"Invalid input ignored."`, and continues reading.

**Please fill the blank parts.**

```python
def analyze_peaks(data, index):
    # Base case: stop when index reaches the last element or list has < 3 items
    if ______________________________________________________:
        return (0, 0)

    # Recursive step for the rest of the list
    rest_count, rest_sum = ____________________________________

    # Check if data[index] is a local peak
    if ______________________________________________________:
        return (______________________________________________)
    else:
        return (rest_count, rest_sum)

readings = []
while True:
    val = input("Enter reading (or 'done'): ")
    if val.lower() == "done":
        break
    try:
        num = _________________________________________________
        readings.append(num)
    except __________________________________________________:
        print("Invalid input ignored.")

count, total = analyze_peaks(readings, 1)
print("Peak count:", count)
print("Peak sum:", total)
```

---

### **(25P) Question 2: File Operations, Sets, Dictionaries & Sorting**
*(Konular: Hafta 4-5 Dosya İşlemleri, Set, Dict, Lambda Sıralama + Hafta 6 Try-Except)*

A university records student lab attendance in a text file named `attendance.txt`. Each line contains a student ID and a lab session code separated by a comma (e.g., `202601,LAB3`). A student may accidentally scan their ID multiple times for the same lab session.

The Python program below performs the following tasks:
1. Opens `attendance.txt` safely using `try-except` (`FileNotFoundError`).
2. Reads each line, strips whitespace, splits by `","`, and stores the **unique lab sessions** attended by each student in a dictionary where keys are student IDs (`str`) and values are **`set`** objects.
3. Using a **list comprehension**, extracts all student IDs who attended **at least 3 unique labs**.
4. Sorts the qualifying students first by the **number of unique labs attended (descending)**, and in case of a tie, by **student ID (ascending / alphabetical)**.

**Please fill the blank parts.**

```python
attendance_map = {}

try:
    with open("attendance.txt", "r") as infile:
        for line in infile:
            parts = line.strip().split(",")
            if len(parts) != 2:
                continue
            student_id, lab_code = parts, parts

            if student_id not in attendance_map:
                attendance_map[student_id] = __________________

            attendance_map[student_id].________________________

    # List comprehension: students with >= 3 unique labs
    qualified = [
        sid for sid, labs in attendance_map.items()
        if __________________________________________________
    ]

    # Sort by (-lab_count, student_id) using built-in sorted()
    sorted_qualified = sorted(
        qualified,
        key=lambda sid: _____________________________________
    )

    for sid in sorted_qualified:
        print(f"{sid}: {len(attendance_map[sid])} labs")

except ______________________________________________________:
    print("Error: attendance.txt file not found.")
```

---

### **(30P) Question 3: Object-Oriented Programming (Inheritance & Polymorphism)**
*(Konular: Hafta 7-8 Class, Inheritance, Method Overriding, `super()`, Polymorphism)*

A cloud service provider calculates monthly billing fees for different types of server instances using object-oriented programming:
1. **`Server` (Parent Class):**
   - Stores `server_id` (str) and `hours_used` (int).
   - `calculate_bill()` returns `hours_used * 2` (base rate: 2 TL/hour).
2. **`GPUServer` (Subclass of `Server`):**
   - Has an additional attribute `gpu_count` (int).
   - Overrides `calculate_bill()`: adds `gpu_count * 50` to the base bill returned by the parent class (`super()`).
3. **`BackupServer` (Subclass of `Server`):**
   - Has an additional attribute `storage_gb` (int).
   - Overrides `calculate_bill()`: calculates `base_bill + (storage_gb // 10)`, **but** the total bill is capped at a **maximum of 500 TL** (if it exceeds 500, return 500).
4. **Main Program:**
   - Reads `N` server records from input (`STANDARD <id> <hours>`, `GPU <id> <hours> <gpus>`, or `BACKUP <id> <hours> <gb>`), stores all objects in a single list `fleet`, and prints each server's ID and bill polymorphically, followed by the total fleet revenue.

**Please fill the blank parts.**

```python
class Server:
    def __init__(self, server_id, hours_used):
        self.server_id = server_id
        self.hours_used = hours_used

    def calculate_bill(self):
        return self.hours_used * 2

class GPUServer(___________________________________________):
    def __init__(self, server_id, hours_used, gpu_count):
        _____________________________________________________
        self.gpu_count = gpu_count

    def calculate_bill(self):
        base = ______________________________________________
        return base + (self.gpu_count * 50)

class BackupServer(________________________________________):
    def __init__(self, server_id, hours_used, storage_gb):
        _____________________________________________________
        self.storage_gb = storage_gb

    def calculate_bill(self):
        total = super().calculate_bill() + (self.storage_gb // 10)
        return ______________________________________________

fleet = []
n = int(input())
for _ in range(n):
    parts = input().split()
    stype, sid, hours = parts, parts, int(parts)
    if stype == "STANDARD":
        fleet.append(Server(sid, hours))
    elif stype == "GPU":
        fleet.append(GPUServer(sid, hours, int(parts)))
    elif stype == "BACKUP":
        fleet.append(BackupServer(sid, hours, int(parts)))

total_revenue = 0
for srv in fleet:
    bill = __________________________________________________
    total_revenue += bill
    print(f"{srv.server_id}: {bill} TL")

print(f"Total Revenue: {total_revenue} TL")
```

---

### **(25P) Question 4: Tkinter GUI (`grid()`, `Listbox`, `Scrollbar`, `StringVar`, `bind()`)**
*(Konular: Hafta 8 Tkinter GUI)*

The Tkinter GUI program below displays a list of courses and their credit values from a dictionary `courses`.
* A vertical `Scrollbar` (`yscroll`) is attached to the right side of the `Listbox` (`lstCourses`), spanning 3 rows (`rowspan=3`).
* When the user **left-clicks** (`<<ListboxSelect>>`) a course in the `Listbox`, its credit is displayed inside a **read-only** `Entry` (`entCredit`) using `conOFcredit`.
* When the user **right-clicks** (`<Button-3>`) inside the `Listbox`, the displayed course list (`course_names`) is sorted alphabetically and updated in the `Listbox`.

**Please fill the blank parts.**

```python
from tkinter import *

courses = {"COM1007": 6, "MAT1001": 5, "FIZ1001": 4, "ENG1001": 3, "TUR1001": 2}
course_names = list(courses.keys())

def show_credit(event):
    if not lstCourses.curselection():
        return
    selected = ______________________________________________
    conOFcredit.set(str(courses[selected]))

def sort_courses(event):
    course_names.sort()
    conOFcourses.set(________________________________________)

window = Tk()
window.title("Course Explorer")

conOFcourses = StringVar()
conOFcredit = StringVar()

Label(window, text="Courses:").grid(row=0, column=0, sticky=W)

# Scrollbar must be created before Listbox
yscroll = Scrollbar(window, orient=VERTICAL)
yscroll.grid(row=1, column=1, rowspan=3, sticky=__________)

lstCourses = Listbox(
    window,
    width=15,
    height=4,
    listvariable=conOFcourses,
    yscrollcommand=__________________________________________
)
lstCourses.grid(row=1, column=0, rowspan=3, sticky=_________)
yscroll["command"] = ________________________________________
conOFcourses.set(tuple(course_names))

Label(window, text="Credits:").grid(row=1, column=2, sticky=E, padx=5)
entCredit = Entry(
    window,
    textvariable=conOFcredit,
    state=___________________________________________________,
    width=10
)
entCredit.grid(row=1, column=3, padx=5)

lstCourses.bind(___________________________, show_credit)
lstCourses.bind(___________________________, sort_courses)

window.mainloop()
```

---

✏️ **Nasıl ilerleyelim?**  
Boşluklara gelecek cevaplarını soru soru yazıp paylaşabilirsin; birlikte Midterm puanlama mantığıyla tek tek kontrol edelim. İstersen doğrudan eksiksiz **Cevap Anahtarını** da paylaşabilirim!