
# Introduction to R

R is a language and environment for statistical computing and graphics. R and its libraries/packages implement a wide variety of statistical (linear and nonlinear modeling, classical statistical tests, time-series analysis, classification, clustering, …) and graphical techniques, and is highly extensible. 

* Vast capabilities, a wide range of statistical and graphical techniques
* Excellent community support: mailing list, blogs, tutorials
* Easy to extend by writing new functions

---

<h2>Contents</h2>

<!-- TOC -->

- [1. Lab Setup and basics in R](#1-lab-setup-and-basics-in-r)
    - [1.1 R Basics](#11-r-basics)
        - [1.1.1 Installing and Loading Libraries](#111-installing-and-loading-libraries)
        - [1.1.2 Using R help](#112-using-r-help)
    - [1.2 Assigning variables](#12-assigning-variables)
    - [1.3 Calling R functions and inspecting data](#13-calling-r-functions-and-inspecting-data)
- [2. Working with Data in R](#2-working-with-data-in-r)
    - [2.1 Working with data.frames in R](#21-working-with-dataframes-in-r)
    - [2.2 Summarize data in a data.frame](#22-summarize-data-in-a-dataframe)
    - [2.3 Adding columns](#23-adding-columns)
    - [2.4 Replacing data entries](#24-replacing-data-entries)
- [3. Exporting data](#3-exporting-data)
    - [3.1 Save the output as a csv file](#31-save-the-output-as-a-csv-file)
    - [3.2 Save the output as an R object](#32-save-the-output-as-an-R-object)
- [4. Basic statistics](#4-basic-statistics)
- [5. Simple graphs](#5-simple-graphs)
    - [5.1 Boxplots](#51-boxplots)
    - [5.2 Histograms](#52-histograms)
<!-- /TOC -->

-----


## 1. Lab Setup and basics in R

1. Option: Use **RStudio** (free and open-source integrated development environment for R)

* Start the RStudio program
* Open a new document and save the file.

**ADD IMAGE - RSTUDIO Interface

* The window in the upper-left is your R script. This is where you will write instructions for R to carry out.
* The window in the lower-left is the R console. This is where results will be displayed.

2. Option: Use the **terminal**. This is what I am going to be using today:

Start R session:

```R
R
```

<img src="{{ "/assets/img/labs/lab_7_1_R_start.png" | prepend: site.baseurl }}" alt="Terminal"/>


End R session:

```R
q()
```

<img src="{{ "/assets/img/labs/lab_7_1_R_start.png" | prepend: site.baseurl }}" alt="Terminal"/>


### 1.1 R Basics

* Execute commands.
* Try tab completion. 

Add three plus three. 

```R
3 + 3
```

Calculate the square root of 7.

```R
sqrt(7)
```

#### 1.1.1 Installing and Loading Libraries   

Install and load a package. From experience, if you receive the error `command not found` - make sure you have loaded the library! (Made this mistake one too many times).  

```R
install.packages("ggplot2")
library(ggplot2)
```

Alternative: In Rstudio, go to the "Packages" tab and click the "Install" button.
Search in the pop-up window and click "Install".


### 1.1.2 Using R help

```R
help(help)
help(sqrt)
?sqrt
```


### 1.2 Assigning variables 

Values can be assigned names and used in subsequent operations.

The ```<-``` (less than followed by a dash) or ```=``` operator is used to save values. The name on the left gets the value on the right.

```R
sqrt(7) #calculate the square root of 7; the result is not stored anywhere

x <- sqrt(7) #assign result to a variable named x
```

### 1.3 Calling R functions and inspecting data

We will use an example project of the most popular baby names in the United States and the United Kingdom. A cleaned and merged version of the data file is available at ***http://tutorials.iq.harvard.edu/R/Rintro/dataSets/babyNames.csv***.


In order to read data from a file, you have to know what kind of file it is. 

```R
?read.csv
```
-----

Q. What would you use for other file types?

------

Read in the file and assign the result to the name `baby.names`.

```R
baby.names = read.csv(file="http://tutorials.iq.harvard.edu/R/Rintro/dataSets/babyNames.csv")
```

Look at the first 10 lines:

```R
head(baby.names)
```

What kind of object is our variable?

```R
class(baby.names)
str(baby.names)
```


## 2. Working with Data in R

Here we will work further with the 'baby.names' files that you loaded in above.

### 2.1 Working with data.frames in R 

Usually, data read into R will be stored as a **data.frame**.

* A data.frame is a list of vectors of equal length
* Each vector in the list forms a column
* Each column can be a different type of vector
* Typically columns are variables and the rows are observations

A data.frame has two dimensions corresponding to the number of rows and the number of columns (in that order).



Check the dimensions of the data.frame then extract the first three rows of the data.frame.
```R
dim(baby.names)
baby.names[1:3,]
```

Extract the first three columns of the data.frame.
```R
baby.names[,1:3]
```

Output a specific columns of the data.frame.
```R
baby.names$Name
```

### 2.2 Summarize data in a data.frame  

Using the base function `sum()`. Have many babies were called "jill"?

```R
sum(baby.names$Name == "jill")
```

Extract rows where Name == "jill". This can also be done with the `subset` command in R. 

```R
baby.names[baby.names$Name == "jill",]
subset(baby.names, Name == "jill")
```

	
#### Relational and logical operators

Operator | Meaning
--- | --- | ---
`==` | equal to
`!=` | not equal to
`>` | greater than
`>=` | greater than or equal to
`<` | less than
`<=` | less than or equal to
`%in%` | contained in
`&` | and
`|` | or

------

Exercise # 1:  

How many female babies are listed in the table?   

How many babies were born after 2003? Save the subset in a new dataframe.   

-----


### 2.3 Adding columns

Add a new column specifying the country.

```R
head(baby.names)
table(baby.names$Location)
```

Output: 
```
> head(baby.names)
           Location Year    Sex    Name Count  Percent Name.length
1 England and Wales 1996 Female  sophie  7087 2.394273           6
2 England and Wales 1996 Female   chloe  6824 2.305421           5
3 England and Wales 1996 Female jessica  6711 2.267245           7
4 England and Wales 1996 Female   emily  6415 2.167244           5
5 England and Wales 1996 Female  lauren  6299 2.128055           6
6 England and Wales 1996 Female  hannah  5916 1.998662           6
```

```
> table(baby.names$Location)

               AK                AL                AR                AZ 
             8685             31652             23279             42775 
               CA                CO                CT                DC 
           133257             35181             21526             11074 
               DE England and Wales                FL                GA 
             8625            227449             77218             58715 
               HI                IA                ID                IL 
            12072             22748             16330             66576 
               IN                KS                KY                LA 
            40200             24548             27041             35370 
               MA                MD                ME                MI 
            33190             35279             10030             51601 
               MN                MO                MS                MT 
            32946             37078             24520              9759 
               NC                ND                NE                NH 
            51874              8470             17549              9806 
               NJ                NM                NV                NY 
            47219             18673             21894             89115 
               OH                OK                OR                PA 
            55633             29857             27524             53943 
               RI                SC                SD                TN 
             9020             29738              9687             39714 
               TX                UT                VA                VT 
           113754             29828             44859              5519 
               WA                WI                WV                WY 
            41231             32858             13726              5786 
```

```R
baby.names$Country = "US"
baby.names$Country[baby.names$Location == "England and Wales"] = "UK"
head(baby.names)
```

Output: 
```
> head(baby.names)
           Location Year    Sex    Name Count  Percent Name.length Country
1 England and Wales 1996 Female  sophie  7087 2.394273           6      UK
2 England and Wales 1996 Female   chloe  6824 2.305421           5      UK
3 England and Wales 1996 Female jessica  6711 2.267245           7      UK
4 England and Wales 1996 Female   emily  6415 2.167244           5      UK
5 England and Wales 1996 Female  lauren  6299 2.128055           6      UK
6 England and Wales 1996 Female  hannah  5916 1.998662           6      UK
```

```R
table(baby.names$Country)
```

### 2.4 Replacing data entries

Especially when it comes to metadata - some cleaning may be needed before you run statistics. Here lets take a look at the sex column. 

```R
table(baby.names$Sex)
```

Do you notice any discrepancy in the output?

If we ran statistics on this column it would be confused by the classification of `Males` here. To fix the column you can run:

```R
baby.names$Sex = gsub("M$", "Male", baby.names$Sex)
```

Why do we need the ```$``` sign? What happens if we omit it? 

Check the output table again.


## 3. Exporting data

Now that we have made some changes to our data set, we might want to save those changes to a file.

### 3.1 Save the output as a csv file

```R
getwd() # Check current working directory. Is this where you want to save your file?
dir.create("R_Tutorial") # Create a new directory
setwd("/Users/melanie/R_tutorial") # Change the current working directory 
write.csv(baby.names, file="babyNames_v2.csv")
```

How would you save other file formats?

Locate and open the file outside of R.


### 3.2 Save the output as an R object

```R
save(baby.names, file="babyNames.Rdata")
```

How do you load an R object? 

```R
?load
```

## 4. Basic statistics 

Descriptive statistics of single variables are straightforward:

Find the mean of baby name lengths: 

```R
mean(baby.names$Name.length)
```

Find the median of baby name lengths:

```R
median(baby.names$Name.length)
```

Find the standard deviation of baby name lengths:

```R
sd(baby.names$Name.length)
```

Summarize the baby name lengths:

```R
summary(baby.names$Name.length)
```

----

Exercise #3: 

Which are the longest names? 

Which are the shortest names?

----

```R
summary(baby.names)
```



## 5. Simple graphs


### 5.1 Boxplots

Compare the length of baby names for boys and girls using a boxplot.

```R
boxplot(Name.length~Sex,data=baby.names)
```

Adding colour to the boxplot:

```R
boxplot(Name.length~Sex,data=baby.names, col=c("cornflowerblue", "deeppink3"))
```

Change the layout of the plot:
* Add a plot title.
* Add a title to the y-axis.
* Change the color of the boxplot. A good place to look up color names are:
    * http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf
    * http://colorbrewer2.org/#type=sequential&scheme=BuGn&n=3


### Save plot as a pdf 

```R
pdf(file="boxplot.pdf")

boxplot(Name.length~Sex,data=baby.names, col=c("cornflowerblue", "deeppink3"))

dev.off()
```


### 5.2 Histograms

How many names were recorded for each year?

* Check the timeframe that is included in the table.
* How many records were obtained in total?

```R
hist(baby.names$Year)
```

----

Exercise # 4:
Take a look at ```?hist``` and change the layout of the plot.

----
