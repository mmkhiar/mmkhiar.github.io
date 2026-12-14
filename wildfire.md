[Home](index.html) \| [About](about.html) \| [Resume](resume.html) \|
[Wildfire](wildfire.html) \| [Lake District](lake-district.html) \|
[Kilauea](kilauea.html) \| [COVID](covid.html)

---

# United States Wildfires

**Tools:** ArcGIS Online (Map Viewer), ArcGIS Dashboards, Arcade, HTML

**Completed:** November 2026

![Dark-themed ArcGIS dashboard centered on California. A list of fire incidents on the left shows each fire's type, discovery age, daily acres and a red total-acres badge. The map in the middle marks wildfires in red and prescribed burns in teal. Panels on the right show 15 injuries, 1 residence destroyed, and 169 total fires with 30 less than 10% contained.](images/US_Wildfire_Dashboard.png)

*Screenshot taken December 13, 2026. The data is live, so the numbers change every 15 minutes.*

*Interactive version, live as of December 2026: [US Wildfires Dashboard](https://www.arcgis.com/apps/dashboards/e823581c0ecf4fffbca2809d1dd38d2f)*

## The question

Where are fires burning in the United States right now, how big are they, and how many are still almost completely uncontained?

## Data

- USA Current Wildfires feature service (Esri, ArcGIS Living Atlas), from the U.S. Department of the Interior, Office of Wildland Fire. Incident points come from the Integrated Reporting of Wildland-Fire Information system (IRWIN) and fire perimeters from the National Interagency Fire Center (NIFC). The service updates every 15 minutes.
- Human Geography Dark Map basemap: Esri, TomTom, Garmin, FAO, NOAA, USGS, OpenStreetMap contributors, and the GIS User Community.

## Method

In ArcGIS Online Map Viewer, I added the USA Current Wildfires feature service by its ArcGIS REST API endpoint, set the Current Incidents and Current Perimeters layers to refresh every 15 minutes, and switched to a dark basemap. I trimmed the incident pop-up down to daily acres, percent contained, cause, and the managing agency. From that web map I created an ArcGIS Dashboard with a dark theme and added a list of incidents formatted with an Arcade expression and custom HTML. I then added an indicator that counts all active fires with a filtered reference for fires less than 10% contained, and a second indicator comparing total injuries with residences destroyed. Finally, I resized the panels and centered the map on California.

## A design choice I made and why

I used a dark theme for both the basemap and the dashboard. A dashboard is meant to be read at a glance, and on a dark background the red and teal fire symbols and the red acreage badges are the brightest things on the screen, so the eye goes straight to the fires instead of the roads and labels.

## A limitation of this map

The red "Total" badge in the list is not a real total. Following the lab instructions, the Arcade expression multiplies DailyAcres by the number of days since the fire was discovered, but DailyAcres already reports how big the fire is now. For the Bee Haven fire, that turns 2,060 acres into 109,180. The fire count also mixes wildfires with prescribed burns, so 169 fires does not mean 169 wildfires.

## What I would do differently

I would rewrite the Arcade expression so the badge shows the fire's actual size plus a growth rate (acres divided by days since discovery), and use the IncidentTypeCategory field to split the fire count into wildfires and prescribed burns.

---

[Back to all projects](index.html)
