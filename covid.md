[Home](index.html) \| [About](about.html) \| [Resume](resume.html) \|
[Wildfire](wildfire.html) \| [Lake District](lake-district.html) \|
[Kilauea](kilauea.html) \| [COVID](covid.html)

---

# New York City COVID-19 Rates

**Tools:** ArcGIS Pro, ArcGIS Online (Map Viewer), ArcGIS Instant Apps (Swipe)

**Completed:** September 2026

![Choropleth map titled COVID-19 Case Rates by ZIP Code, New York City, 2020. ZIP codes are shaded in five classes from light to dark orange, with a legend, north arrow, scale bar, and data credits.](images/New_York_City_Covid_Rates.png)

*Interactive version, live as of December 2026: [New York City COVID-19 Swipe Map](https://rccgis24.maps.arcgis.com/apps/instant/basic/index.html?appid=8aa3e96e2088430c98e02740d087155b)*

## The question

Does population density foreshadow how the covid rates of transmission affect a city?

## Data

The data comes from:

- US Census States Feature Layer provided by Esri; U.S. Department of Commerce, Census Bureau; U.S. Department of Commerce (DOC), National Oceanic and Atmospheric Administration (NOAA), National Ocean Service (NOS), National Geodetic Survey (NGS)
- COVID Cases Distribution and COVID-19 Cases USA layers from the Center for Systems Science and Engineering (CSSE) at Johns Hopkins University.
- USA Freeway System of the National Highway Planning Network, published by the Federal Highway Administration as part of the National Transportation Atlas Databases for the United States.

## Method

The goal of this project was to see how COVID spread among different population densities in New York City. We first cleaned the data and presented the different population densities, then overlaid the COVID data for New York City.

## A design choice I made and why

For the COVID rates, I wanted the design to be easy to read and understand. I chose orange and used saturation to differentiate the zip codes.

For the swipe map, it was a little different, as three layers overlapped (you can disable a layer to focus on the other two). The three layers were COVID counts in orange bubbles, population density (ranging from light yellow to dark purple), and COVID infection rates, shown in blue with saturation indicating density. Population density ranged from light yellow to dark purple to highlight the large difference in New York City.

The swipe map shows that lower-density areas were hit harder than high-density areas.

## A limitation of this map

The city of New York is pretty long, and it was hard to get it into one screen without a lot of extra space on the side. Also, the count bubbles consistently ended up bigger than the ZIP code they represent. One way to overcome that limitation was to make the bubbles smaller, but it would compress the data, as a lot of the bubbles then looked very similar.

## What I would do differently

I would test the pattern instead of judging it by eye. The swipe map suggests lower-density ZIP codes were hit harder, so I would export the ZIP code table and run a correlation in Python between population density and case rate, then add a second variable such as household size or income to see whether density is really the driver.

---

[Back to all projects](index.html)
