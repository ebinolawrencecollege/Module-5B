# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program

```python
import numpy as np

# Create a 2D array
arr = np.array([[3, 7, 1],
                [6, 2, 9],
                [4, 5, 8]])

# Sort each column in ascending order
sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)

print("\nArray after column-wise sorting:")
print(sorted_arr)
```

## Output

```text
Original array:
[[3 7 1]
 [6 2 9]
 [4 5 8]]

Array after column-wise sorting:
[[3 2 1]
 [4 5 8]
 [6 7 9]]
```

## Result
Thus, the NumPy program to sort the elements of a 2D array column-wise in ascending order was executed successfully.
