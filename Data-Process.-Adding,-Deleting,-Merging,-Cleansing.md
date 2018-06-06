## Adding Deleting Merging DataFrame/Series
### Adding
* Just put new key name to DataFrame Object.
```
A_df[new_column_name] = B_(df|Series)
```
### Deleting
* Refer [Data Cleanse](#Data Cleanse) for deleting specific cells.
* Specify `inplace = True` to reflect the deletion. Or else assign to new DataFrame Object.
* For columns `axis=1`. For row `axis=0` 
```
A_df.drop(["nameofcolumn", "nameofcolumn2","nameofcolumn3"], axis=1, inplace=True)
```
* If there are lot of column to delete... Use below.
```
A_df.drop(A_df.columns[1:11],axis=1, inplace= True)
```
### Merging
* pd.concat is useful when **number of rows are same** OR **have index**.
* `ignore_index=True`: Does not take account of the index.
```
AB_df=pd.concat([A_df,B_df],ignore_index=True)
```

* pd.merge is an option to take when you want to join on particular key field. `how` attribute have `right`,`left`,`outer`.
```
AB_df = A_df[["ID","Grade"]].merge(B_df[['ID','Count','Average']], left_on="ID", right_on="ID", how='inner')
```



## Data Cleanse
### Replacing
* As alternative of `replace` you can use `map` method. Differential is that `map` will output **Null** if there are no replacement.
```
replace_dictionary = {"SS":9.0,"S":8.0,"A1":7.0,"A2":6.0,"B1":5.0,"B2":4.0,"C1":3.0,"C2":2.0,"D":1.0}
A_df.replace({"評価": replace_dictionary})
```
### Handling NaN
```
A_df.dropna()
A_df[A_df["na_contain"].notna()]
A_df = A_df.fillna(0)
```
### Noramlization
* Why we need to normalize? If you are using distance based algorithm without taking account of variance, this will affect other fields
```
from sklearn import preprocessing
x = A_df[['columnname']].values.astype(float)
min_max_scaler = preprocessing.MinMaxScaler()
A_df[['columnname']] = min_max_scaler.fit_transform(x)
```
### Changing the column type
```
A_df["Floatnum"] = A_df["Floatnum"].astype(float)
```
* Changing into datetime need a little creation.
```
A_df["datetime"].apply(pd.to_datetime)
```
### Concatenate cell across the columns
```
AB_df["年度季節"]=A_df["年度"].astype(str) + '-' +A_df["月"].map({"1月":"春","2月":"春"})
```