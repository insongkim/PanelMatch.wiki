First, create a smaller subset of the data to make things a little easier to see and work with for the purposes of these examples.
```{r}
uid <-unique(dem$wbcode2)[1:10]
subdem <- dem[dem$wbcode2 %in% uid, ]
DisplayTreatment(unit.id = "wbcode2", time.id = "year", treatment = 'dem', data = subdem)
```
![](https://github.com/adamrauh/panel-data/blob/master/dtplot0.png)

We can use the new `findAllTreated` function to give us a list of treated units (their unique identifiers, and time of treatment, t) that might have a matched set of control units. This information comes in the form of a data frame object, with each row representing a particular pair. Then we can use the output of this function to help find matched sets. This is done using the `get.matchedsets` function. It is capable of handling a single id + t pair for which to find matches -- or multiple pairs at once. This returns a 'matched.set' object. In practice, this object is a named list with some added attributes (lag, names of variables, refinement method). Each entry in the list is a vector containing the unit ids of control units that are in a matched set. Additionally, each entry corresponds to a t/id pair and the names of each member of the list will reflect this, with a `[id varable]`.`[time variable]` name scheme. Matched set objects are implemented as lists, but the default printing behavior is that of a data frame. One can toggle a `verbose` option for more information to print as a list.

One new assumption that must be made (at least, for right now) to use these functions is that unit ids must be integers and time variable data must be sequential integers. In practice, converting the data to conform with these expectation is not burdensome. One can use `as.factor` and `as.integer` functions to format data appropriately. 


```{r}
treateds <- findAllTreated(subdem, "dem", "year", "wbcode2")
msets <- get.matchedsets(treateds$year, treateds$wbcode2, subdem, 4, "year", "wbcode2", "dem")
names(msets)
[1] "4.1992"  "4.1997"  "6.1973"  "6.1983"  "7.1991"  "7.1998"  "12.1992" "13.2003"
```
```{r}
#data frame printing view: useful as a summary view with large data sets
print(msets)

  wbcode2 year matched.set.size
1       4 1992                3
2       4 1997                1
3       6 1973                5
4       6 1983                6
5       7 1991                5
6       7 1998                0
7      12 1992                3
8      13 2003                3


#prints as a list, shows all data at once
print(msets, verbose = T)

$`4.1992`
[1]  2  3 13

$`4.1997`
[1] 7

$`6.1973`
[1]  2  4  7 12 13

$`6.1983`
[1]  2  3  4  7 12 13

$`7.1991`
[1]  2  3  4 12 13

$`7.1998`
numeric(0)

$`12.1992`
[1]  2  3 13

$`13.2003`
[1]  2  3 12

attr(,"lag")
[1] 4
attr(,"t.var")
[1] "year"
attr(,"id.var")
[1] "wbcode2"
attr(,"treated.var")
[1] "dem"
```
The '[' and '[[' operators are implemented and should work intuitively. 

Using '[' returns a subsetted "matched.set" object (list). Note how, by default, it prints like the full form of the `matched.set`. Using '[[' will return the unit ids of the control units in the specified matched set. Alternatively, you can use the `extract.set` function to get a matched set for a particular treated unit. Since `matched.set` objects are just lists with attributes, you can expect the `[` and `[[` functions to work similarly to how they would with a list. 
```{r}
msets[1]
  wbcode2 year matched.set.size
1       4 1992                3

#prints the control units in this matched set
msets[[1]]
[1]  2  3 13

in.set <- extract.set(msets, 4, 1992)
print(in.set)
  wbcode2 year matched.set.size
1       4 1992                3
```

Calling `plot` on a `matched.set` object will display a histogram of the sizes of the matched sets. 

```{r}
plot(msets)
```
![](https://github.com/adamrauh/panel-data/blob/master/freqplot1.png)
The `summary` function provides a variety of information about the sizes of matched sets, number of empty sets, lag size, and also a data frame with some useful summary overview information. This "overview" data frame from the `summary` function is actually what gets printed by default when calling `print` on a `matched.set` object, so if one wanted to interact with that `data.frame` object, you could do that with the `overview` item from  `summary`. The `summary` function also has an option to print only the `overview` data frame. Toggle this by setting `verbose = FALSE`

```{r}
print(summary(msets))
$overview
  wbcode2 year matched.set.size
1       4 1992                3
2       4 1997                1
3       6 1973                5
4       6 1983                6
5       7 1991                5
6       7 1998                0
7      12 1992                3
8      13 2003                3

$set.size.summary
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    2.50    3.00    3.25    5.00    6.00 

$number.of.treated.units
[1] 8

$num.units.empty.set
[1] 1

$lag
[1] 4

print(summary(msets, verbose = FALSE))

$overview
  wbcode2 year matched.set.size
1       4 1992                3
2       4 1997                1
3       6 1973                5
4       6 1983                6
5       7 1991                5
6       7 1998                0
7      12 1992                3
8      13 2003                3

```

Passing a matched set (one treated unit and its corresponding set of controls) to the `DisplayTreatment` function will visually highlight the lag window histories used to create the matched set. There is also an option to only display units from the matched set (and the treated unit), which can be achieved by setting `show.set.only` to `TRUE`.

```{r}
DisplayTreatment(unit.id = "wbcode2", time.id = "year", treatment = 'dem', data = subdem, matched.set = msets[1])
```
![](https://github.com/adamrauh/panel-data/blob/master/dtplot1.png)
```{r}
DisplayTreatment(unit.id = "wbcode2", time.id = "year", treatment = 'dem', data = subdem, matched.set = msets[1], show.set.only = T)
```
![](https://github.com/adamrauh/panel-data/blob/master/dtplot2.png)

