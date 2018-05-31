## Popular import Settings
`import pandas as pd`\
`import numpy as np`\
`import time`\
`import re`\
`import matplotlib.pyplot as plt`\
## MachineLearning
`from sklearn import linear_model`\
`from sklearn.decomposition import PCA`\

## Reading from files
When reading Japanse Charactered Directory _engine="python"_ is needed
You can apply to txt as well.

` pd.read_csv('A.(csv|txt)', engine="python")`\
`pd.read_excel("A.xlsx",dtype={"ID":'str',"Code":'int'})`

