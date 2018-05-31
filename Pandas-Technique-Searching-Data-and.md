## Searching Data
* I use below a lot to just see what kind of data is in the DataFrame.
> A_df.head()

* Searching by word. Hard Matching.
> A_df[A_df["name"]=="ogawa"] 

* Searching by word. Fuzzy Matching.
> A_df[ A_df["name"].str.contains("ogawa")]

* Searchig using several column. Maybe difficult searching.
> grade_list = ["A","B","C"]\
> A_df[(A_df["Grade"].isin(grade_list)) & (A_df["name"] != "ogawa")]