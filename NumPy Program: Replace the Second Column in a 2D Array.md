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

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))
print("Enter elements row-wise separated by space:")
data = [list(map(int, input().split())) for _ in range(rows)]
arr = np.array(data)

new_col = list(map(int, input("Enter new column elements separated by space: ").split()))

arr = np.delete(arr, 1, axis=1)
arr = np.insert(arr, 1, new_col, axis=1)

print("Updated array:")
print(arr)
```

## Output
```text
Enter number of rows: 3
Enter number of columns: 3
Enter elements row-wise separated by space:
1 2 3
4 5 6
7 8 9
Enter new column elements separated by space: 10 20 30
Updated array:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
```

### Output Screenshot
![Output](outputs/03_NumPy_Replace_Second_Column.png)

## Result
Thus, the NumPy program to delete and replace the second column of a 2D array has been executed successfully and verified.
