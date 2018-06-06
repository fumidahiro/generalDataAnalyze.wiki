## Popular import Settings
```
import pandas as pd
import numpy as np
import time
import re
import matplotlib.pyplot as plt
```
## Machine Learning
```
from sklearn import linear_model
from sklearn.decomposition import PCA
```
## Reading from files
See [Pandas Document](https://pandas.pydata.org/pandas-docs/stable/index.html) for more information.
* When reading Japanse Charactered directory name, `engine="python"` is needed
```
A_df = pd.read_csv('Directory/A.(csv|txt)', engine="python")
```

* dtype for specifying type.(Python automatically decide the type but the accuracy is not good)
* `encoding="cp932"` is also an option for Japanese Char.
```
A_df = pd.read_excel("A.xlsx",dtype={"ID":'str',"Code":'int'},encoding="cp932")
```

* When it is taking too long you may want to record the time
```
start_time= time.time()
print(time.time()-start_time)
```



## Validating Data
* For instant check of imported DataFram try below
```
A_df.shape
A_df.head()
A_df.describe()
```
* When you want to validate time dependent data.Try using `shift(-1)` to compare with one above row.
```
A_df[(A_df["column"] > A_df.shift(-1)["column"])
```