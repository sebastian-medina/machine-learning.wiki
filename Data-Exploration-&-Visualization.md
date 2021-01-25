## common practices when exploring & visualizing data (in kernels)

### Data Exploration

 - preview dataset: `df.head()`
 - check number of records: `len(df)`
 - check type of columns in dataset: `df.types`
 - examine missing values: `df.isnull().sum()`
 - dropping columns: `df.drop(['',''], axis=1, inplace=True)`
 - replace NaNs with 0s: `df.fillna({'': 0}, inplace=True)` 
 - exploring **unique categorical values**: `df.column_name.unique()`
 - unique values for all categorical columns:
```
for i in df.columns:
    print(f'{i} has: ', df[i].nunique(), ' unique values')
```
 - checking top 10 for any numerical type column: `top_column_name = df.column.value_counts().head(10)`
 - create additional df from current df (with example above): `top_column_name_df = pd.DataFrame(top_column_name)`
 - rename column name: `df.rename(columns={'':''}, inplace=True)`
 - techniques for filtering out values, e.g. visualizing without outliers: `df_new = df[df.column < 1000]`


### Data Visualization
 - bar plotting with **seaborn**:
```
viz_1 = sns.barplot(x="host_id", y="p_count", data=top_host_df, palette='Blues_d')
viz_1.set_title('Hosts with most listings')
viz_1.set_ylabel('Listing Count')
viz_1.set_xlabel('Host IDs')
viz_1.set_xticklabels(viz_1.get_xticklabels(), rotation=45)
```
 - violinplot for density & distribution of chosen column:
```
viz_2 = sns.violinplot(data=sub_6, x='neighbourhood_group', y='price')
viz_2.set_title('Density/Dist of prices per Neighbourhood Group')
```
 - catplot for showing column & sub-column count:
```
viz_3 = sns.catplot(x='neighbourhood', hue='neighbourhood_group', col='room_type',
    data=sub_7, kind='count')    
    
viz_3.set_xticklabels(rotation=90)    
```