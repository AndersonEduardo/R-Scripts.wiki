## First, we need Java itself, check if it's installed

Write in Terminal: `java -version`

If it returns `The program java can be found in the following packages`, then Java hasn't been installed yet, so execute the following command: `sudo apt-get install default-jre`. This will install the Java Runtime Environment (JRE).

## Then install JDK

Write in Terminal: `sudo apt-get install default-jdk`

## Then assotiate the JDK installed with R

Run in Terminal: `sudo R CMD javareconf`

## Add ppa

Add `ppa` for spatial tools in Ubuntu. Execute: `sudo add-apt-repository ppa:ubuntugis/ppa && sudo apt-get update`

## Install necessary packages

Execute: `sudo apt-get install libgdal1-dev libproj-dev libgdal-dev`

## Install package in R

In R, execute: `install.packages("rJava")`
and/or: `install.packages("rgdal")`

Done!

There might be some errors displayed during package installation - just don't look at it (I did and all was fine).