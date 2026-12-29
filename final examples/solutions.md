# COM1007 Computer Programming II

## FINAL EXAM (PRACTICE) - ANSWER KEY - 2026-2027 FALL

**Computer Engineering Department, Ankara University**\
*(Toplam: 100 Puan — Süre: 90 Dakika)*

---

### (20P) Question 1: Recursion, Try-Except & Signal Filtering

*(Konular: Hafta 6 Recursion & Try-Except + Hafta 1-4 Listeler)*

```python
def analyze_peaks(data, index):
    # Base case: stop when index reaches the last element or list has < 3 items
    if len(data) < 3 or index >= len(data) - 1:
        return (0, 0)

    # Recursive step for the rest of the list
    rest_count, rest_sum = analyze_peaks(data, index + 1)

    # Check if data[index] is a local peak
    if data[index] > data[index - 1] and data[index] > data[index + 1]:
        return (rest_count + 1, rest_sum + data[index])
    else:
        return (rest_count, rest_sum)

readings = []
while True:
    val = input("Enter reading (or 'done'): ")
    if val.lower() == "done":
        break
    try:
        num = int(val)
        readings.append(num)
    except ValueError:
        print("Invalid input ignored.")

count, total = analyze_peaks(readings, 1)
print("Peak count:", count)
print("Peak sum:", total)
```

---

### (25P) Question 2: File Operations, Sets, Dictionaries & Sorting

*(Konular: Hafta 4-5 Dosya İşlemleri, Set, Dict, Lambda Sıralama + Hafta 6 Try-Except)*

```python
attendance_map = {}
try:
    with open("attendance.txt", "r") as infile:
        for line in infile:
            parts = line.strip().split(",")
            if len(parts) != 2:
                continue
            student_id, lab_code = parts[0], parts[1]
            if student_id not in attendance_map:
                attendance_map[student_id] = set()
            attendance_map[student_id].add(lab_code)

    # List comprehension: students with >= 3 unique labs
    qualified = [
        sid for sid, labs in attendance_map.items()
        if len(labs) >= 3
    ]

    # Sort by (-lab_count, student_id) using built-in sorted()
    sorted_qualified = sorted(
        qualified,
        key=lambda sid: (-len(attendance_map[sid]), sid)
    )

    for sid in sorted_qualified:
        print(f"{sid}: {len(attendance_map[sid])} labs")

except FileNotFoundError:
    print("Error: attendance.txt file not found.")
```

---

### (30P) Question 3: Object-Oriented Programming (Inheritance & Polymorphism)

*(Konular: Hafta 7-8 Class, Inheritance, Method Overriding, super(), Polymorphism)*

```python
class Server:
    def __init__(self, server_id, hours_used):
        self.server_id = server_id
        self.hours_used = hours_used

    def calculate_bill(self):
        return self.hours_used * 2

class GPUServer(Server):
    def __init__(self, server_id, hours_used, gpu_count):
        super().__init__(server_id, hours_used)
        self.gpu_count = gpu_count

    def calculate_bill(self):
        base = super().calculate_bill()
        return base + (self.gpu_count * 50)

class BackupServer(Server):
    def __init__(self, server_id, hours_used, storage_gb):
        super().__init__(server_id, hours_used)
        self.storage_gb = storage_gb

    def calculate_bill(self):
        total = super().calculate_bill() + (self.storage_gb // 10)
        return min(total, 500)

fleet = []
n = int(input())
for _ in range(n):
    parts = input().split()
    stype, sid, hours = parts[0], parts[1], int(parts[2])
    if stype == "STANDARD":
        fleet.append(Server(sid, hours))
    elif stype == "GPU":
        fleet.append(GPUServer(sid, hours, int(parts[3])))
    elif stype == "BACKUP":
        fleet.append(BackupServer(sid, hours, int(parts[3])))

total_revenue = 0
for srv in fleet:
    bill = srv.calculate_bill()
    total_revenue += bill
    print(f"{srv.server_id}: {bill} TL")

print(f"Total Revenue: {total_revenue} TL")
```

---

### (25P) Question 4: Tkinter GUI (`grid()`, `Listbox`, `Scrollbar`, `StringVar`, `bind()`)

*(Konular: Hafta 8 Tkinter GUI)*

```python
from tkinter import *

courses = {"COM1007": 6, "MAT1001": 5, "FIZ1001": 4, "ENG1001": 3, "TUR1001": 2}
course_names = list(courses.keys())

def show_credit(event):
    if not lstCourses.curselection():
        return
    selected = lstCourses.get(lstCourses.curselection()[0])
    conOFcredit.set(str(courses[selected]))

def sort_courses(event):
    course_names.sort()
    conOFcourses.set(tuple(course_names))

window = Tk()
window.title("Course Explorer")

conOFcourses = StringVar()
conOFcredit = StringVar()

Label(window, text="Courses:").grid(row=0, column=0, sticky=W)

# Scrollbar must be created before Listbox
yscroll = Scrollbar(window, orient=VERTICAL)
yscroll.grid(row=1, column=1, rowspan=3, sticky=NS)

lstCourses = Listbox(
    window,
    width=15,
    height=4,
    listvariable=conOFcourses,
    yscrollcommand=yscroll.set
)
lstCourses.grid(row=1, column=0, rowspan=3, sticky=NSEW)
yscroll["command"] = lstCourses.yview

conOFcourses.set(tuple(course_names))

Label(window, text="Credits:").grid(row=1, column=2, sticky=E, padx=5)
entCredit = Entry(
    window,
    textvariable=conOFcredit,
    state="readonly",
    width=10
)
entCredit.grid(row=1, column=3, padx=5)

lstCourses.bind("<<ListboxSelect>>", show_credit)
lstCourses.bind("<Button-3>", sort_courses)

window.mainloop()
```