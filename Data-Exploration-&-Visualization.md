## common practices when exploring & visualizing data (in kernels)

### Data Exploration

 - preview dataset: `df.head()`
 - check dataset shape (rows x cols): `df.shape`
 - check number of records: `len(df)`
 - check type of columns in dataset: `df.dtypes`
 - examine continuous (numerical) values: `df.describe()`
 - examine missing values: `df.isnull().sum()`
 - dropping columns: `df.drop(['',''], axis=1, inplace=True)`
 - dropping duplicates - check: `df.duplicated()` & action: `df.drop_duplicates(inplace=True)`
 - replace NaNs with 0s: `df.fillna({'': 0}, inplace=True)` 
 - print all column names: `df.columns`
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
 - techniques: catching repeated substrings in columns such as 'name': 
```
from collections import Counter

# empty list to put name strings
_names_ = []

# append all names
for name in df.name:
    _names_.append(name)

# func to split all strings into separate strings
def split_name(name):
    spl = str(name).split()
    return spl

# empty list for count of substrings (words)
_names_for_count_ = []

# get name str, use split func, append to list above
for x in _names_:
    for word in split_name(x):
        word = word.lower()
        _names_for_count_.append(word)

# top 25 for viz
top_25 = Counter(_names_for_count_).most_common()
top_25 = top_25[0:25]

# new df for viz
sub_25 = pd.DataFrame(top_25)
sub_25.rename(columns={0: 'Words', 1: 'Count'}, inplace=True)
sub_25.head()
```
 - nr. largest of a column (top 10 for ex): `df_ = df.nlargest(10, 'column_name')`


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
 - scatterplot - plotting map style (usually need longitude & latitude)
```
viz_4 = sub_6.plot(kind='scatter', x='longitude', y='latitude', label='availability_365', c='price', cmap=plt.get_cmap('jet'),  
  colorbar=True, alpha=0.4, figsize=(10,8))

viz_4.legend()
```
 - correlation matrix:
```
corr = df.corr(method='kendall')
plt.figure(figsize=(15,8))
sns.heatmap(corr, annot=True)
df.columns
```
 - Field count for bar viz:
```
df['column_name'].unique()

sns.countplot(df['column_name'], palette="plasma")
fig = plt.gcf()
fig.set_size_inches(10,10)
plt.title('title column')
```