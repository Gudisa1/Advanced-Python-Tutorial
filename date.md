# 🧠 Python Datetime Module

The `datetime` module in Python is used for working with **dates and times**. Python doesn’t have a built-in date type, but `datetime` provides **date, time, and datetime objects** to make working with dates easy.

---

## 1️⃣ Getting the Current Date and Time

```python
import datetime

x = datetime.datetime.now()  # Get current date and time
print(x)
```

**Output Example:**

```
2025-10-06 13:39:50.886823
```

✅ The output contains:

* Year, Month, Day
* Hour, Minute, Second
* Microsecond

---

## 2️⃣ Accessing Specific Components of a Date

Once you have a `datetime` object, you can access its components:

```python
import datetime

x = datetime.datetime.now()

print(x.year)      # 2025
print(x.month)     # 10
print(x.day)       # 6
print(x.hour)      # 13
print(x.minute)    # 39
print(x.second)    # 50
print(x.strftime("%A"))  # Day of the week, e.g., Monday
```

✅ **Key concept:** `strftime()` formats the date/time into a **readable string** using format codes.

---

## 3️⃣ Creating Date Objects

You can create a **custom date** using `datetime()`:

```python
import datetime

x = datetime.datetime(2020, 5, 17)  # year, month, day
print(x)
```

**Output:**

```
2020-05-17 00:00:00
```

* **Optional parameters:** `hour`, `minute`, `second`, `microsecond`, `tzinfo`

---

## 4️⃣ Formatting Dates with `strftime()`

* `strftime()` converts a datetime object into a **string format**.
* You can customize **how the date appears** using format codes.

```python
import datetime

x = datetime.datetime(2018, 6, 1)
print(x.strftime("%B"))  # Full month name
```

**Output:**

```
June
```

---

### 📌 Common `strftime` Format Codes

| Code | Description               | Example   |
| ---- | ------------------------- | --------- |
| `%a` | Weekday short             | Wed       |
| `%A` | Weekday full              | Wednesday |
| `%d` | Day of month              | 31        |
| `%b` | Month short               | Dec       |
| `%B` | Month full                | December  |
| `%m` | Month number              | 12        |
| `%y` | Year short                | 18        |
| `%Y` | Year full                 | 2018      |
| `%H` | Hour 00-23                | 17        |
| `%I` | Hour 00-12                | 05        |
| `%p` | AM/PM                     | PM        |
| `%M` | Minute                    | 41        |
| `%S` | Second                    | 08        |
| `%f` | Microsecond               | 548513    |
| `%j` | Day of year               | 365       |
| `%U` | Week number, Sunday first | 52        |
| `%W` | Week number, Monday first | 52        |
| `%%` | Percent sign              | %         |

> There are many more codes to format dates for ISO 8601, local time, century, and timezones.

---

## 5️⃣ Example: Formatting Full Date

```python
import datetime

x = datetime.datetime.now()
formatted = x.strftime("%A, %d %B %Y %I:%M %p")
print(formatted)
```

**Possible Output:**

```
Monday, 06 October 2025 01:39 PM
```

* `%A` → Full weekday name
* `%d` → Day of the month
* `%B` → Full month name
* `%Y` → Full year
* `%I:%M %p` → Hour:Minute AM/PM

✅ `strftime` makes **human-readable dates** for printing or logs.

---

## 🧩 Mini Coding Challenge: Datetime

**Task:**

1. Import `datetime` and create a variable `my_birthday` for your birthday.
2. Print the **weekday** of your birthday using `strftime()`.
3. Print how many **days are left** until your next birthday from today.

**Hints:**

* Use `datetime.datetime.now()` to get today’s date.
* Subtract two dates to get a `timedelta` object.
* Access `.days` from `timedelta` to get the number of days.

---

