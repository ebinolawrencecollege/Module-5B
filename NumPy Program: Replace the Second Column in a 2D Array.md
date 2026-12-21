# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```python
import numpy as np

# Create the original 2D array
arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

# Define the new column
new_column = np.array([20, 50, 80])

# Delete the second column (index 1)
arr_without_second = np.delete(arr, 1, axis=1)

# Insert the new column at index 1
updated_arr = np.insert(arr_without_second, 1, new_column, axis=1)

print("Original array:")
print(arr)

print("\nNew column:")
print(new_column)

print("\nArray after replacing the second column:")
print(updated_arr)
```

## Output

```text
Original array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]

New column:
[20 50 80]

Array after replacing the second column:
[[ 1 20  3]
 [ 4 50  6]
 [ 7 80  9]]
```

## Result
Thus, the NumPy program to replace the second column of a 2D array with a new column was executed successfully.
