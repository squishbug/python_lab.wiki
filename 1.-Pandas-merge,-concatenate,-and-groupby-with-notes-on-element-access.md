There are many situations where you may want to combine two or more pandas data frames into a single entity. For example, you may have two spreadsheets containing the same data for two different years--you may want to concatenate them together to create a two-year dataset for analysis. Or, you may have two data frames containing data for the same time period, but with different attributes in each, and you want to examine them in a single frame. 

Pandas merge, join, and concatenate functions are the tools you would use in this situation. The documentation is well-written and helpful: [https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html](https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html). 

Here are some simple examples that highlight common uses of merge and concatenate (join is a less-flexible version of merge).

Start by importing pandas and defining a couple of small datasets (note: these are not tied to reality in any way).

```python
import pandas as pd

temps1 = pd.DataFrame({'city' : ['NY','Atlanta','St. Luis'], 
'region' : ['East','East','East'],
'avg_temp' : [60, 90, 95]})

temps2 = pd.DataFrame({'city' : ['Tucson','LA','Chicago'], 
'region' : ['West','West','Middle'],
'avg_temp' : [100, 92, 50]})

visit_months = pd.DataFrame({'city' : ['NY','Atlanta','St. Luis','Tucson','LA','Chicago','Charleston'],
'best_month' : ['June','March','March','November','August','July','January']})
```

## Concatenate

To combine the `temps1` and `temps2` into a single data frame, use `concat`:

```python
temps = pd.concat([temps1, temps2], axis=0)
```

Now content of `temps` is:
```
       city  region  avg_temp
0        NY    East        60
1   Atlanta    East        90
2  St. Luis    East        95
0    Tucson    West       100
1        LA    West        92
2   Chicago  Middle        50
```
Note that the index is taken directly from the constituent data frames `temps1` and `temps2`. This could create issues later, so let's reset the index (note: must specify inplace=True. We use drop=True to avoid creating a new column in the dataframe called "index"):
```python
temps.reset_index(drop=True, inplace=True)
```

You can also concatenate along the other axis: `temps = pd.concat([temps1, temps2], axis=1)` would give you:
```
       city region  avg_temp     city  region  avg_temp
0        NY   East        60   Tucson    West       100
1   Atlanta   East        90       LA    West        92
2  St. Luis   East        95  Chicago  Middle        50
```
but let's stick with the first way.

## Merge

Now say we want to see the best month to visit along with the avg temperature. We'll use `merge` to combine `temps` and `visit_months`:
```python
city_data = pd.merge(temps, visit_months)
```
By default, `merge` does an _inner join_, aligning on _all the matching columns_ between the two data frames. So the contents of `city_data` are:
```
       city  region  avg_temp best_month
0        NY    East        60       June
1   Atlanta    East        90      March
2  St. Luis    East        95      March
3    Tucson    West       100   November
4        LA    West        92     August
5   Chicago  Middle        50       July
```
This is the result of an inner join on `city`, since that is the only common column between `temps` and `visit_months`. 

We can explicitly specify which column(s) to align on (using `on`), and whether we want to do an inner, left, right, or outer join (using `how`) (see here for an explanation of the different types of joins: [https://www.diffen.com/difference/Inner_Join_vs_Outer_Join](https://www.diffen.com/difference/Inner_Join_vs_Outer_Join)).
```python
city_data = pd.merge(temps, visit_months, how='outer', on='city')
```
Now `city_data` has an additional entry for Charleston (with missing data for region and avg_temp):
```
         city  region  avg_temp best_month
0          NY    East      60.0       June
1     Atlanta    East      90.0      March
2    St. Luis    East      95.0      March
3      Tucson    West     100.0   November
4          LA    West      92.0     August
5     Chicago  Middle      50.0       July
6  Charleston     NaN       NaN    January
```

## Dealing with missing data

When your data is missing, like the region and avg_temp data for Charleston in city_data, you have different options to deal with it. What you do (and whether you do anything at all!) depends on your application. 

### Dropping the missing data

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.dropna.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.dropna.html)

You can drop the rows of your data frame where data is missing, using `dropna`. To drop all rows where any values whatsoever are missing, do
```python
city_data.dropna()
```
Note: if you want to modify the original dataframe using `dropna`, you have to add the argument `inplace=True`:
```python
city_data.dropna(inplace=True)
```
You can only drop rows if they're missing data in a specific column or list of columns:
```python
city_data.dropna(subset=['city'], inplace=True)
```
would only drop data if the city name is missing. 

### Updating the missing data

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.update.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.update.html)

You can use `update` to fill in data from a different data frame. Here's one way you could add region data to your `visit_months` dataframe.
```python
# First, add a column for region, and fill it with null strings
visit_months['region'] = ''
# Next, use "update" with to update the data in visit_months with data from temps
visit_months.update(temps['region'])
```
Update always aligns on the index.

### Filling in the missing data

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html#pandas.DataFrame.fillna](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html#pandas.DataFrame.fillna)

You can fill in the missing values with a default value using `fillna`. Make sure you understand what you're doing! If you want to run statistics on a column you are better off with missing values, otherwise you can bias your results. 

To fill all the missing values with a default value, you can do:
```python
city_data.fillna("I DON'T KNOW", inplace=True)
```
Note: you must use `inplace=True` to modify city_data directly. Output:
```
         city        region      avg_temp best_month
0          NY          East            60       June
1     Atlanta          East            90      March
2    St. Luis          East            95      March
3      Tucson          West           100   November
4          LA          West            92     August
5     Chicago        Middle            50       July
6  Charleston  I DON'T KNOW  I DON'T KNOW    January
```

To do a more sophisticated replacement, you can specify different default values for different columns.
```python
city_data.fillna({'region' : "UNKNOWN REGION", 'avg_temp' : -999}, inplace=False)
```
Output:
```
         city          region  avg_temp best_month
0          NY            East      60.0       June
1     Atlanta            East      90.0      March
2    St. Luis            East      95.0      March
3      Tucson            West     100.0   November
4          LA            West      92.0     August
5     Chicago          Middle      50.0       July
6  Charleston  UNKNOWN REGION    -999.0    January
```

## Operating on groups of data

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html)

When analyzing data, you often have to operate on subsets of the dataframe at one time. In this case, pandas `groupby` is a handy tool. Say you want to find the highest `avg_temp` by `region`. You could do this using:
```python
max_temps = temps.groupby("region").avg_temp.max()
```
Breaking this down, `temps.groupby("region")` tells pandas to operate on blocks of data grouped by region. Then `.avg_temp` selects the column you want to operate on, and `.max()` finds the max in that column, for each block of data. The output stored to `max_temps` is:
```
region
East       95
Middle     50
West      100
```

To do more sophisticated operations, you may want to access the individual blocks of data created by the `groupby` operation. To store the `groupby` object, you can do:
```python
groups = temps.groupby("region")
```
The output of `type(groups)` is `<class 'pandas.core.groupby.generic.DataFrameGroupBy'>`. This is a pandas object that deals with the grouping, not a dataframe.

You can get a specific data block using `get_group`:
```python
groups.get_group('East')
```
returns:
```
       city region  avg_temp
0        NY   East        60
1   Atlanta   East        90
2  St. Luis   East        95
```

You can iterate over the groups:
```python
for grp_name, grp in groups:
    print("group name is '{}'".format(grp_name))
    print(grp)
    print('-----\n')
```
would print the output:
```
group name is 'East'
       city region  avg_temp
0        NY   East        60
1   Atlanta   East        90
2  St. Luis   East        95
-----

group name is 'Middle'
      city  region  avg_temp
5  Chicago  Middle        50
-----

group name is 'West'
     city region  avg_temp
3  Tucson   West       100
4      LA   West        92
-----
```

## Quick notes on accessing elements of a dataframe

[https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html)
[https://www.shanelynn.ie/select-pandas-dataframe-rows-and-columns-using-iloc-loc-and-ix/](https://www.shanelynn.ie/select-pandas-dataframe-rows-and-columns-using-iloc-loc-and-ix/)

To access elements of a dataframe, it's best to use `.loc` or `.iloc`. For very fast access to a single element, use `.at` or `.iat`.

For access using index values or boolean arrays, you would use `.loc` or `.at`:
```python
temps.loc[temps.region=='West']  # return the rows where region is "West"
temps.loc[temps.avg_temp.between(90,100)]  # returns the rows where avg_temp is between 90 and 100
temps.loc[0]  # returns the SINGLE ROW where the INDEX is 0
temps.loc[0, ["city","region"]]  # returns city and region in the SINGLE ROW where the INDEX is 0 (as a pandas series)
temps.loc[[0], ["city","region"]]  # returns city and region in the SINGLE ROW where the INDEX is 0 (as a pandas data frame)
temps.at[0, "city"]  # returns city where the INDEX is 0 (as a pandas data frame)
```

To access elements by row and column number, use `.iloc` or `.iat`:
```python
temps.iloc[:3]  # return rows 0,1,2
temps.iloc[0:2] # returns rows 0,1
temps.iloc[0:2, :2] # returns rows 0,1 and columns 0,1
temps.iat[0, 0]  # returns SINGLE VALUE at 0th row and 0th column
```

To illustrate the difference (and potential "gotcha"), let's mix up the rows in temps:
```python
temps.sort_values("city", inplace=True)
```
Now `temps` is:
```
       city  region  avg_temp
1   Atlanta    East        90
5   Chicago  Middle        50
4        LA    West        92
0        NY    East        60
2  St. Luis    East        95
3    Tucson    West       100
```

The output of `temps.loc[[3]]` is:
```
     city region  avg_temp
3  Tucson   West       100
```
and of `temps.iloc[[3]]`:
```
  city region  avg_temp
0   NY   East        60
```

To get all the index values _between_ 4 and 3 ("between" as ordered in the dataframe), `temps.loc[4:3]` gives:
```
       city region  avg_temp
4        LA   West        92
0        NY   East        60
2  St. Luis   East        95
3    Tucson   West       100
```
while `temps.iloc[4:3]` returns an empty frame.