## Issue with rgl installation in Ubuntu

The package hypervolume returns:

`ERROR: compilation failed for package ‘rgl’`

The problem is not with R. It looks like some essential packages are missing from Ubuntu for this installation. Try installing libftgl2 package from the terminal (Ubuntu). You can use this code:

`sudo apt-get install libftgl2`

You can also try install Freetype2 directly, if you are okay to add another PPA. Try this code:

`sudo add-apt-repository ppa:glasen/freetype2`

Then this:

`sudo apt update && sudo apt install freetype2-demos libfreetype6-dev`

Then restart your R session and try install the package hypervolume again:

`> install.packages('hypervolume')`

: )




