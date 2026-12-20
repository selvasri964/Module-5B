# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd
student_data1 = {
    'name': ['Aman', 'Kamal', 'Amjad'],
    'score': [79.5, 29.0, 90.5]
}
student_data2 = {
    'name': ['Rohan', 'Amit', 'Sumit'],
    'score': [45.0, 32.0, 65.0]
}
df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)
result = pd.concat([df1, df2], axis=0)
print(result)
```
## Output

<img width="277" height="237" alt="image" src="https://github.com/user-attachments/assets/d5514d42-f78e-4304-80d4-ae13b3b13e22" />


## Result

Thus,the python program to join two DataFrames using pandas is excecuted successfully.
