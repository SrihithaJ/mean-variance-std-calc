# Mean–Variance–Standard Deviation Calculator

A small Python + NumPy project that calculates key descriptive statistics for a 3×3 dataset.  
Built originally as part of a learning exercise and later extended for portfolio presentation.

---

## 🧠 Features
- Accepts a list of **exactly nine numbers**
- Converts it into a 3×3 NumPy array
- Computes:
  - Mean
  - Variance
  - Standard Deviation
  - Maximum
  - Minimum
  - Sum  
- Returns results by:
  - Columns (axis=0)
  - Rows (axis=1)
  - Flattened array (all elements)

---

## 📊 Example

```python
from mean_var_std import calculate
import pprint

res = calculate([0,1,2,3,4,5,6,7,8])
pprint.pprint(res)
