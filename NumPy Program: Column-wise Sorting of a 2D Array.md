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

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))
print("Enter elements row-wise separated by space:")
data = [list(map(int, input().split())) for _ in range(rows)]

arr = np.array(data)
sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Column-wise sorted array:")
print(sorted_arr)
```

## Output
```text
Enter number of rows: 2
Enter number of columns: 3
Enter elements row-wise separated by space:
4 1 3
2 5 0
Original array:
[[4 1 3]
 [2 5 0]]
Column-wise sorted array:
[[2 1 0]
 [4 5 3]]
```

### Output Screenshot
![Output](outputs/01_NumPy_Column_Sort.png)

## Result
Thus, the NumPy program to sort a 2D array column-wise in ascending order has been executed successfully and verified.
