## Searching Data
### Get Index & Column names
```
A_df.index.tolist()
A_df.columns.tolist()
```

### Get cell specified to column & row
* I use below a lot to just see what kind of data is in the DataFrame.
```
A_df.head()
```

* Searching by word. Hard Matching.
```
A_df[A_df["name"]=="ogawa"] 
```

* Searching by word. Fuzzy Matching.
```
A_df[ A_df["name"].str.contains("ogawa")]
```
* Searchig using several column. More difficult searching.
```
grade_list = ["A","B","C"]
A_df[(A_df["Grade"].isin(grade_list)) & (A_df["name"] != "ogawa")]
```

* Slicing column. Using List of column name.IF existing column order of DataFrame is important.
```
list_need_columnname = ['column2','column1']
A_df[A_df.columns & list_need_columnname]
```

* Slicing column. Using loc.column order depends on the List.RECOMMENDED.
```
list_need_columnname = ['column2','column1']
A_df.loc[:,list_need_columnname]
```