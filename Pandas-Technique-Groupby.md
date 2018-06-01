## Groupby
* Set `as_index` as `False` for not using as index after grouped.
```
A_grouped = A_df.groupby('ID', as_index=False)
```

* Set what kind of function you want to apply to grouped object.
```
A_aggr=A_grouped\
    .aggregate({"Grade":"size","Assess":"mean"})\
    .rename(columns = {"Grade":"GradeCount","Assess":"AverageAssess"})
```