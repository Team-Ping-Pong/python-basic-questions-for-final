# Question 2 — Household Energy Monitoring

**Difficulty:** Medium  
**Suggested time:** 20 minutes

A household energy monitoring system calculates the daily electricity consumption of different appliances and groups them by room.

There are three types of appliances:

- **Normal appliance:** Operates for the specified number of hours.
- **Timed appliance:** Cannot operate longer than its predefined time limit.
- **Standby appliance:** Consumes its active power during operating hours and its standby power during the remaining hours of the day.

Energy consumption is calculated in kilowatt-hours (kWh): `Energy = Power (watts) × Time (hours) / 1000`.

Each input record contains `room_name type appliance_name power hours extra`. The `extra` value represents:

- `normal`: An unused value of 0.
- `timed`: Maximum operating hours.
- `standby`: Standby power in watts.

The program must create the appropriate appliance objects, store appliances in their corresponding rooms, calculate the total energy consumption of each room, and display the room with the highest consumption.

Rooms must be displayed in their first appearance order. If multiple rooms have the same highest consumption, select the first one.

Assume that there is at least one input record and all operating hours are between 0 and 24.

Complete the five missing lines.

### Example input

```text
5
Kitchen normal Kettle 1000 2 0
Bedroom standby TV 100 4 5
Kitchen timed Heater 1500 5 2
Bedroom normal Lamp 60 10 0
Study timed Fan 80 1 3
```

### Expected output

```text
Kitchen 5.00
Bedroom 1.10
Study 0.08
Peak: Kitchen
```

### Program

```python
class Appliance:
    def __init__(self, name, power):
        self.name = name
        self.power = power

    def energy(self, hours):
        return self.power * hours / 1000

class TimedAppliance(Appliance):
    def __init__(self, name, power, limit):
        super().__init__(name, power)
        self.limit = limit

    def energy(self, hours):
        # __________ (1) __________
        return super().energy(actual_hours)

class StandbyAppliance(Appliance):
    def __init__(self, name, power, standby_power):
        super().__init__(name, power)
        self.standby_power = standby_power

    def energy(self, hours):
        active_energy = super().energy(hours)
        # __________ (2) __________
        return active_energy + standby_energy

class Room:
    def __init__(self, name):
        self.name = name
        self.readings = []

    def add(self, appliance, hours):
        self.readings.append([appliance, hours])

    def total_energy(self):
        total = 0
        for appliance, hours in self.readings:
            # __________ (3) __________
        return total

def create_appliance(kind, name, power, extra):
    if kind == "timed":
        return TimedAppliance(name, power, extra)
    elif kind == "standby":
        return StandbyAppliance(name, power, extra)
    return Appliance(name, power)

def find_peak_room(rooms):
    best = rooms[0]
    for room in rooms[1:]:
        # __________ (4) __________
            best = room
    return best

def main():
    n = int(input())
    rooms = {}
    for i in range(n):
        room_name, kind, name, p, h, e = input().split()
        appliance = create_appliance(kind, name, int(p), int(e))
        if room_name not in rooms:
            rooms[room_name] = Room(room_name)
        # __________ (5) __________

    room_list = list(rooms.values())
    for room in room_list:
        print(room.name, f"{room.total_energy():.2f}")
    peak = find_peak_room(room_list)
    print("Peak:", peak.name)

main()
```

<details>
<summary>Answer key with explanations</summary>

1. `actual_hours = min(hours, self.limit)` — Applies the time limit.
2. `standby_energy = self.standby_power * (24 - hours) / 1000` — Calculates energy for the remaining hours.
3. `total += appliance.energy(hours)` — Calls the appropriate overridden method and accumulates its result.
4. `if room.total_energy() > best.total_energy():` — Updates only for a strictly higher total, preserving the first room in a tie.
5. `rooms[room_name].add(appliance, int(h))` — Adds the appliance and its hours to the room.

</details>
