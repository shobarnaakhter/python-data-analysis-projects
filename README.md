# python-data-analysis-projects
Data analysis practice projects using Pythons  (Pandas, Matplotlib) for economic research.
## Certificate
![Data Analysis Certificate](b9ab10ca.jpg)
---

## Course Code Snippets

Here are some practical examples of the code I learned during this course, applied to economic data.

### 1. Basic Data Summary with Pandas

This snippet shows how to load and summarize a sample dataset.

```python
import pandas as pd

# Creating a sample economic dataset
data = {
    'Indicator': ['GDP Growth', 'Inflation', 'Unemployment'],
    'Value_2022': [6.5, 8.2, 5.1],
    'Value_2023': [5.8, 7.5, 5.5],
    'Value_2024_Est': [6.0, 6.8, 5.3]
}

df = pd.DataFrame(data)

print("--- Dataframe ---")
print(df)
print("\n--- Summary Statistics ---")
print(df.describe())
import pandas as pd
import matplotlib.pyplot as plt

# Inflation data
years = [2019, 2020, 2021, 2022, 2023, 2024]
inflation_rate = [2.1, 1.8, 4.5, 8.2, 7.5, 6.8]

# Creating the plot
plt.figure(figsize=(8, 5))
plt.plot(years, inflation_rate, marker='o', linestyle='-', color='red', label='Inflation Rate (%)')

# Adding labels and title
plt.title('Sample Inflation Rate Trend')
plt.xlabel('Year')
plt.ylabel('Inflation Rate (%)')
plt.grid(True)
plt.legend()

# Displaying the plot
plt.show()
