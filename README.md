# Saudi Airspace Closure: Impacts on Gulf Air Connectivity

## About the repository

This is our final project for SYS 6582 at UVA, Fall 2026.
By Joseph Wilkes and Chris Tomley.

## About the project

We wanted to know what happens to air travel in the Gulf if Saudi Arabia closes its airspace. We built a network of the world's airports and direct routes, then closed Saudi Arabia. Routes that land there are removed. Routes that only fly over it have to go around the border, so they get longer as a result. Our project then compares the network before and after Saudi airspace closure to see which airports and countries are hurt the most and who has the most to gain.

## How to run the code

Open `saudi-airspace.Rproj` in RStudio and knit the files in order:

1. `01_load.Rmd` reads and cleans the data
2. `02_network.Rmd` builds the network
3. `03_saudi.Rmd` finds the routes that land in or cross Saudi Arabia
4. `04_closure.Rmd` compares before and after the closure
5. `05_figures.Rmd` makes the charts and the map

You need the packages igraph, sf, geosphere and dplyr.

The `html` folder has the knitted pages, which show the code with its results.

## Data

* Airports and routes: <https://openflights.org/data.html> (2014)
* Country borders: `countries.geojson` (Natural Earth)
