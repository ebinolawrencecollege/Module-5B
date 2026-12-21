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

```python
import pandas as pd

# Create the first DataFrame
student_data1 = {
    'Student': ['Alice', 'Bob'],
    'Marks': [85, 90]
}
df1 = pd.DataFrame(student_data1)

# Create the second DataFrame
student_data2 = {
    'Student': ['Charlie', 'David'],
    'Marks': [88, 92]
}
df2 = pd.DataFrame(student_data2)

# Join the DataFrames row-wise
combined_df = pd.concat([df1, df2], axis=0, ignore_index=True)

print("Combined DataFrame:")
print(combined_df)
```

## Output

```text
Combined DataFrame:
   Student  Marks
0    Alice     85
1      Bob     90
2  Charlie     88
3    David     92
```

## Result
Thus, the Pandas program to join two DataFrames along rows was executed successfully.
