# 🧠 Python Matplotlib Tutorial

Matplotlib is one of the **most popular Python libraries for data visualization**. It allows you to create **graphs, charts, and plots** in a highly customizable way. Let’s break it down.

---

## 1️⃣ What is Matplotlib?

* **Matplotlib** is a **low-level plotting library** in Python.
* “Low-level” means it gives you **fine control** over plots (like lines, axes, and markers).
* It is mostly written in **Python**, but some parts use **C, Objective-C, or JavaScript** for performance and platform compatibility.

**Key Uses:**

* Line plots, scatter plots, bar charts, histograms, pie charts, and more
* Customizing plots: titles, labels, colors, styles, legends
* Exporting plots to images or PDFs

**History:**

* Created by **John D. Hunter**
* Open-source: free to use and contribute

**Source Code:**
[Matplotlib GitHub Repository](https://github.com/matplotlib/matplotlib)

---

## 2️⃣ Installing Matplotlib

If you haven’t installed Matplotlib yet, you can use **pip**:

```bash
pip install matplotlib
```

Or inside a **virtual environment** to keep it project-specific:

```bash
python -m venv myenv
myenv\Scripts\activate   # Windows
source myenv/bin/activate # macOS/Linux
pip install matplotlib
```

---

## 3️⃣ Basic Plotting with Matplotlib

Matplotlib has a submodule called **`pyplot`**, which is commonly imported as `plt`. It provides a **Matlab-style interface** for creating plots.

### Example: Simple Line Plot

```python
import matplotlib.pyplot as plt

# Sample data
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

# Create a line plot
plt.plot(x, y)

# Add title and labels
plt.title("Simple Line Plot")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")

# Show the plot
plt.show()
```

**Explanation:**

* `plt.plot(x, y)` → Plots y vs. x as a line
* `plt.title()` → Adds a title
* `plt.xlabel()` / `plt.ylabel()` → Labels the axes
* `plt.show()` → Displays the plot window

---

## 4️⃣ Types of Plots

Matplotlib supports many types of plots:

* **Line Plot** → `plt.plot()`
* **Scatter Plot** → `plt.scatter()`
* **Bar Chart** → `plt.bar()`
* **Histogram** → `plt.hist()`
* **Pie Chart** → `plt.pie()`

**Example: Scatter Plot**

```python
x = [5, 7, 8, 7, 2, 17]
y = [99, 86, 87, 88, 100, 86]

plt.scatter(x, y)
plt.title("Scatter Plot Example")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.show()
```

---

## 5️⃣ Customizing Plots

Matplotlib allows you to:

* Change **colors** and **line styles**
* Add **markers** to points
* Add **legends** and **grids**
* Save plots to files (`plt.savefig("plot.png")`)

```python
plt.plot(x, y, color='red', marker='o', linestyle='--', label='Data')
plt.legend()
plt.grid(True)
```

---

## 🧩 Mini Coding Challenge: Matplotlib Practice

**Task:**

1. Create a **line plot** for the function `y = x^2` for x values from 0 to 10.
2. Add a **title**, and label the axes as "X Value" and "Squared Value".
3. Customize the line to be **green** with **circle markers** and a **dashed line**.
4. Save the plot as `"squared_plot.png"`.

**Hint:**
# 🧠 Python Matplotlib Tutorial

Matplotlib is one of the **most popular Python libraries for data visualization**. It allows you to create **graphs, charts, and plots** in a highly customizable way. Let’s break it down.

---

## 1️⃣ What is Matplotlib?

* **Matplotlib** is a **low-level plotting library** in Python.
* “Low-level” means it gives you **fine control** over plots (like lines, axes, and markers).
* It is mostly written in **Python**, but some parts use **C, Objective-C, or JavaScript** for performance and platform compatibility.

**Key Uses:**

* Line plots, scatter plots, bar charts, histograms, pie charts, and more
* Customizing plots: titles, labels, colors, styles, legends
* Exporting plots to images or PDFs

**History:**

* Created by **John D. Hunter**
* Open-source: free to use and contribute

**Source Code:**
[Matplotlib GitHub Repository](https://github.com/matplotlib/matplotlib)

---

## 2️⃣ Installing Matplotlib

If you haven’t installed Matplotlib yet, you can use **pip**:

```bash
pip install matplotlib
```

Or inside a **virtual environment** to keep it project-specific:

```bash
python -m venv myenv
myenv\Scripts\activate   # Windows
source myenv/bin/activate # macOS/Linux
pip install matplotlib
```

---

## 3️⃣ Basic Plotting with Matplotlib

Matplotlib has a submodule called **`pyplot`**, which is commonly imported as `plt`. It provides a **Matlab-style interface** for creating plots.

### Example: Simple Line Plot

```python
import matplotlib.pyplot as plt

# Sample data
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

# Create a line plot
plt.plot(x, y)

# Add title and labels
plt.title("Simple Line Plot")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")

# Show the plot
plt.show()
```

**Explanation:**

* `plt.plot(x, y)` → Plots y vs. x as a line
* `plt.title()` → Adds a title
* `plt.xlabel()` / `plt.ylabel()` → Labels the axes
* `plt.show()` → Displays the plot window

---

## 4️⃣ Types of Plots

Matplotlib supports many types of plots:

* **Line Plot** → `plt.plot()`
* **Scatter Plot** → `plt.scatter()`
* **Bar Chart** → `plt.bar()`
* **Histogram** → `plt.hist()`
* **Pie Chart** → `plt.pie()`

**Example: Scatter Plot**

```python
x = [5, 7, 8, 7, 2, 17]
y = [99, 86, 87, 88, 100, 86]

plt.scatter(x, y)
plt.title("Scatter Plot Example")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.show()
```

---

## 5️⃣ Customizing Plots

Matplotlib allows you to:

* Change **colors** and **line styles**
* Add **markers** to points
* Add **legends** and **grids**
* Save plots to files (`plt.savefig("plot.png")`)

```python
plt.plot(x, y, color='red', marker='o', linestyle='--', label='Data')
plt.legend()
plt.grid(True)
```

---

## 🧩 Mini Coding Challenge: Matplotlib Practice

**Task:**

1. Create a **line plot** for the function `y = x^2` for x values from 0 to 10.
2. Add a **title**, and label the axes as "X Value" and "Squared Value".
3. Customize the line to be **green** with **circle markers** and a **dashed line**.
4. Save the plot as `"squared_plot.png"`.

**Hint:**

```python
x = list(range(11))
y = [i**2 for i in x]
```

---


```python
x = list(range(11))
y = [i**2 for i in x]
```

---

