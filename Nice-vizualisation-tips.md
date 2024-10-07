## Basic plots


#### Violin plot

```
# Installation
install.packages('ggplot2')

# Loading
library(ggplot2)

# Getting some data
data(mtcars)
df <- mtcars[, c("mpg", "cyl", "wt")]

# COnvert cyl variable to factor instead of numeric
df$cyl <- as.factor(df$cyl)

# basic plot
p <- ggplot(df, aes(x=cyl, y=mpg, fill = cyl)) + geom_violin(trim=FALSE)

# add distribution
p + stat_summary(fun.data=mean_sdl, mult=1, geom="pointrange", color="red")

# add all points
p + geom_jitter(shape=16, position=position_jitter(0.2))


```
