## More "groupby" operations, and doing two things at the same time

Working with grouped data is often confusing. Using the employees data, we can can do some demonstrative examples that show how "groupby" can be used.

First, we'll load the data into a pandas dataframe:
```python
import pandas as pd
emp = pd.read_excel("Employees.xls")
```

To show the first few rows of the dataframe, use `emp.head()`:
```
   EmployeeID  ManagerID  TerritoryID Title  ...      City StateProvinceName PostalCode    CountryName
0         259      250.0          NaN   NaN  ...   Redmond        Washington      98052  United States
1         278      274.0          6.0   NaN  ...   Calgary           Alberta    T2P 2G8         Canada
2         204       26.0          NaN   NaN  ...   Edmonds        Washington      98020  United States
3          78       26.0          NaN   NaN  ...   Seattle        Washington      98104  United States
4         255      250.0          NaN   NaN  ...  Bellevue        Washington      98004  United States
```

Let's count the number of employees by manager. To do this, we group by `ManagerID`, select the EmployeeID column, and use `count` to get the number of non-null employee IDs. These operations are done left to right.

```python
mngcount = emp.groupby("ManagerID").EmployeeID.count()
```
Because we're operating on a single column, the result is a Series:
```python
mngcount.head()
###
# ManagerID
# 1.0        8
# 16.0       8
# 25.0      30
# 26.0     178
# 227.0      6

type(mngcount)
###
# <class 'pandas.core.series.Series'>
```
BUT we could keep it a dataframe, we just have to be more careful when doing the single columns selection. Using square brackets and a "list" of columns (even if the list has length 1) results in a dataframe. Let's use this approach.
```python
mngcount = emp.groupby("ManagerID")[["EmployeeID"]].count()
```
The resulting data frame is not that easy to read; here's the output of `mngcount.head()`:
```
           EmployeeID
ManagerID            
1.0                 8
16.0                8
25.0               30
26.0              178
227.0               6
```

### Rename Columns

First of all, let's rename the EmployeeID column to EmployeeCount, since it holds a counts of the employees reporting to that manager. To do this, we use the `rename` method, with a dictionary that maps the old column name to the new name. By default, `rename` operates on index values, so we need to specify axis=1. To modify the dataframe in place, we also need `inplace=True`.

```python
mngcount.rename({'EmployeeID' : 'EmployeeCount'}, axis=1, inplace=True)
```

This is a little better...
```
           EmployeeCount
ManagerID               
1.0                    8
16.0                   8
25.0                  30
26.0                 178
227.0                  6
```

### Merging on index and column

However, it's still hard to read! Let's add in the names of the managers. This data is contained in our original data frame `emp`; we'll need to join `mngcount` and `emp`. One must be careful about how to merge this data: you would not just want to make ManagerID in `mngcount` to ManagerID in `emp`! That would give us the names of all the people manager by that manager, which is not the data we're after. Since we want data just on the employee who happens to be a manager, we'll be joining ManagerID in `mngcount` to EmployeeID in `emp`. Since we want to limit our results to just the employees who are managers, we'll use an inner join.

There is one additional complication: ManagerID is the index value in `mngcount`, whereas EmployeeID is just a regular column in `emp`. This is where `left_index/right_index` and `left_on/right_on` come into play. Using `left_index=True` will let pandas know that it should use the index as the join key for the left data frame (`mngcount`). Using `right_on="EmployeeID"` tells pandas that the join key for the right data frame (`emp`) is the column EmployeeID. 

Putting everything together:
```python
mngcountbyname = pd.merge(mngcount, emp[["EmployeeID","FirstName","LastName"]], how='inner', left_index=True, right_on="EmployeeID")
```
Looking at `mngcountbyname.head()`:
```
     EmployeeCount  EmployeeID FirstName  LastName
123              8           1       Ken   Sánchez
106              8          16     David   Bradley
273             30          25     James  Hamilton
101            178          26     Peter     Krebs
66               6         227      Gary    Altman
```
Cleaning this up a little bit:
```
mngcountbyname = mngcountbyname.filter(["FirstName","LastName","EmployeeCount"]).reset_index(drop=True)
```
Gives:
```
  FirstName  LastName  EmployeeCount
0       Ken   Sánchez              8
1     David   Bradley              8
2     James  Hamilton             30
3     Peter     Krebs            178
4      Gary    Altman              6
```

### Doing two things at the same time

It is possible to use groupby to operate on multiple columns at once, using `agg`; `agg` can do different aggregations on different columns. For example, let's get the number of employees for each manager, and the total number that are salaried. To do this:
```python
emp.groupby("ManagerID")[["EmployeeID","SalariedFlag"]].agg({"EmployeeID" : "count", "SalariedFlag" : "sum"})
```
Note that agg uses strings of function names. The result of the above operation is:
```
           EmployeeID  SalariedFlag
ManagerID                          
1.0                 8             7
16.0                8             0
25.0               30            12
26.0              178             0
227.0               6             1
234.0               3             2
235.0               5             0
249.0               9             4
250.0              17             1
263.0               9             7
273.0               3             3
274.0              10            10
285.0               1             1
287.0               3             3
```

Or, compacting everything we did before:
```python
pd.merge(
emp.groupby("ManagerID")[["EmployeeID","SalariedFlag"]].agg({"EmployeeID" : 'count', "SalariedFlag" : 'sum'}).rename({"EmployeeID" : "EmployeeCount", "SalariedFlag" : "SalariedEmployeeCount"}, axis=1),
emp[["EmployeeID","FirstName","LastName"]],
how='inner',
left_index=True,
right_on="EmployeeID"
).filter(["FirstName","LastName","EmployeeCount","SalariedEmployeeCount"]).sort_values("LastName").reset_index(drop=True)
```
Output:
```
   FirstName            LastName  EmployeeCount  SalariedEmployeeCount
0       Syed               Abbas              1                      1
1        Amy             Alberts              3                      3
2       Gary              Altman              6                      1
3      Paula  Barreto  de Mattos              5                      0
4      David             Bradley              8                      0
5      James            Hamilton             30                     12
6    Stephen               Jiang             10                     10
7      Wendy                Kahn              9                      4
8      Peter               Krebs            178                      0
9      Laura              Norman              3                      2
10       Ken             Sánchez              8                      7
11      Jean             Trenary              9                      7
12     Brian             Welcker              3                      3
13    Sheela                Word             17                      1
```

## Dates and times

One data type that is often challenging to those people who have not worked with it before is time/date in python.   The most commonly used python libraries for dealing with date and time objects are `datetime` and `dateutil`. Here are a few simple things that can be done with date and time.

Assume we have loaded `datetime` and `dateutil`:
```python
import datetime as dt
import dateutil as du
```

### Read in date/time from a string
```python
time_str = "Jan 12, 1957 at 5:45PM"
time = du.parser.parse(time_str)
```
Now time is a datetime object:
```
type(time)
###
# <class 'datetime.datetime'>
```
with value: `datetime.datetime(1957, 1, 12, 17, 45)`. 

### Output date/time to a string
The formatting directives can be found here: [https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior). Example:
```python
time.strftime("%Y/%m/%d %H:%M:%S")
###
# '1957/01/12 17:45:00'

time.strftime("%b %d, %Y,  %H:%M:%S")
###
# 'Jan 12, 1957,  17:45:00'
```

### Get the time right now
Get time now as a datetime object:
```python
dt.datetime.now()
###
# datetime.datetime(2019, 10, 5, 23, 27, 2, 718922)
```
Get time now as a Unix timestamp (seconds since midnight Jan 1, 1970):
```python
dt.datetime.timestamp(dt.datetime.now())
###
# 1570332380.311722
```

Going from timestamp to a normal datetime object:
```python
timestamp = 1570332380.311722
dt.datetime.fromtimestamp(timestamp)
###
# datetime.datetime(2019, 10, 5, 23, 26, 20, 311722)
```

### Add time increments
Time 3 weeks later:
```python
time + dt.timedelta(weeks=3)
###
# datetime.datetime(1957, 2, 2, 17, 45)
```

Time 30 months later (use `dateutil` for this):
```python
time + du.relativedelta.relativedelta(months=30)
###
# datetime.datetime(1959, 7, 12, 17, 45)
```

Time 10 years later:
```python
time + du.relativedelta.relativedelta(years=10)
###
# datetime.datetime(1967, 1, 12, 17, 45)
```

### Set the timezone

The timezone can be set when reading a datetime string into python:
```python
time1_str = "10/21/2001 17:30 -0500"
time1 = du.parser.parse(time1_str)
```
It is also possible to add a timezone to an existing datetime object. To do this, import `timezone` from `pytz`:
```python
from pytz import timezone

time2_str = "10/21/2001 17:30"
time2 = du.parser.parse(time2_str)

# Add timezone information to time2 string:
time2 = timezone("UTC").localize(time2)
```

### Get time in desired time zone
Print time1 as is and in EST:
```python
print(time1)
###
# 2001-10-21 17:30:00-05:00

print(time1.astimezone(timezone("EST")))
###
# 2001-10-21 17:30:00-05:00
```

Print time2 as is an as EST:
```python
print(time2)
###
# 2001-10-21 17:30:00+00:00

print(time2.astimezone(timezone("EST")))
###
# 2001-10-21 12:30:00-05:00
```

A nice reference on time zones:
[https://www.saltycrane.com/blog/2009/05/converting-time-zones-datetime-objects-python/](https://www.saltycrane.com/blog/2009/05/converting-time-zones-datetime-objects-python/).