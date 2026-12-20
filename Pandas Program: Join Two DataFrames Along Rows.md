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

student_data1 = pd.DataFrame({
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Danniella Fenton', 'Ryder Storey', 'Bryce Jensen'],
    'marks': [200, 210, 190]
})

student_data2 = pd.DataFrame({
    'student_id': ['S4', 'S5'],
    'name': ['Scarlette Fisher', 'Carla Williamson'],
    'marks': [201, 200]
})

result_data = pd.concat([student_data1, student_data2], axis=0)
print(result_data)
```

## Output
```text
  student_id              name  marks
0         S1  Danniella Fenton    200
1         S2      Ryder Storey    210
2         S3      Bryce Jensen    190
0         S4  Scarlette Fisher    201
1         S5  Carla Williamson    200
```

### Output Screenshot
![Output](outputs/05_Pandas_Join_DataFrames_Rows.png)

## Result
Thus, the Pandas program to join two DataFrames along rows using `pd.concat()` has been executed successfully and verified.
