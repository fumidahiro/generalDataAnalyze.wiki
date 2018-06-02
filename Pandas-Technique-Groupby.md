## Groupby
* Set `as_index` as `False` for not using as index after grouped.
```
A_grouped = A_df.groupby('ID', as_index=False)
```
* Method that is useful.
* size(): show how many record each group have.
* len(A_grouped): show the number of grouped records  
```
A_grouped.size()
A_grouped.size().to_dict() 
len(A_grouped)
```

* Set what kind of function you want to apply to grouped object.
```
A_aggr=A_grouped\
    .aggregate({"Grade":"size","Assess":"mean"})\
    .rename(columns = {"Grade":"GradeCount","Assess":"AverageAssess"})
```

