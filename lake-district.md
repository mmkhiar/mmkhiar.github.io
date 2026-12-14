[Home](index.html) \| [About](about.html) \| [Resume](resume.html) \|
[Wildfire](wildfire.html) \| [Lake District](lake-district.html) \|
[Kilauea](kilauea.html) \| [COVID](covid.html)

---

# Lake District Fells

**Tools:** ArcGIS Online (Map Viewer), Arcade, ArcGIS StoryMaps

**Completed:** November 2026

![Map of the fells of Lake District National Park in England. Each peak is a green triangle, larger for taller peaks and darker green for more prominent peaks, over a pale hillshade basemap with lakes and rivers inside the park boundary. A legend explains prominence in meters and height in meters.](images/Lake_District_Fells.png)

![Close-up of Scafell Pike, drawn as the darkest triangle, with its pop-up open. The pop-up lists a height of 978 meters and a prominence of 912 meters, links to a photo of the peak, and includes a diagram comparing height and prominence.](images/Lake_District_Scafell_Pike.png)

![Opening screen of the Lake District Fells StoryMap. The title, subtitle "Explore the peaks of England's Lake District National Park," byline Munnir Khiar and the date November 16, 2026 sit on a pale green panel beside a photo of green, rocky fells with a small tarn under a cloudy sky.](images/Lake_District_StoryMap_Cover.png)

*The StoryMap's opening screen. Cover photo from iStock, licensed by Esri for the Cartographic creations tutorial.*

![Aerial photo of the rocky, boulder-covered summit of Scafell Pike, with hikers gathered at the top and hazy mountain ridges behind it.](images/Scafell_Pike_Photo.png)

*The peak of Scafell Pike, from the StoryMap. Photo: WhitecombeRD, iStock, licensed by Esri.*

*Interactive version, live as of December 2026: [Lake District Fells StoryMap](https://storymaps.arcgis.com/stories/4a271c26ae1b4992acada80dcc76d393) | [Web map](https://rccgis24.maps.arcgis.com/apps/mapviewer/index.html?webmap=f6e1c7ffa1434e2db711c72e6ca0cdeb)*

## The question

Where are the tallest and most prominent mountains in England's Lake District, and how can one interactive map show both height and prominence to visitors who have never been there?

## Data

- Fells: adapted from The Database of British and Irish Hills v18 (CSV of peaks with height, prominence, and coordinates).
- National park boundaries: National Parks (England), Natural England and the Department for Environment, Food & Rural Affairs, 2024, from ArcGIS Living Atlas. Contains Ordnance Survey data.
- Lakes: UK Lakes Portal, UK Centre for Ecology & Hydrology. Taylor, P.J. (2021), Spatial inventory of UK waterbodies.
- Rivers: OS Open Rivers, Esri UK and Ordnance Survey, 2024.
- Basemap: GB Light Grey, GB Hillshade, and GB Cartographic, Esri UK. Contains OS data and OS Zoomstack, 2023.
- Photos: the cover photo and the Scafell Pike photo (WhitecombeRD) are from iStock, licensed by Esri for the Cartographic creations tutorial. The height and prominence diagram is by Esri.

## Method

I uploaded the fells CSV to ArcGIS Online as a hosted feature layer and opened it in Map Viewer. I styled each peak with two variables, triangle size for height and a green color ramp for prominence, and used a filter and visible ranges so the other national parks appear only when zoomed out and the fells appear only when zoomed in. I replaced the basemap with Esri UK's British National Grid layers, added hillshade and contours, and clipped the lakes and rivers to the park boundary with a Destination In blend mode. I built pop-ups with an Arcade expression that links each peak to a photo, labeled the peaks with at least 250 meters of prominence, and laid the map out in ArcGIS StoryMaps as a five-slide guided tour with a custom theme and data credits.

## A design choice I made and why

I changed the map's projection from Web Mercator to the British National Grid by switching to Esri UK basemaps. Web Mercator stretches areas and distances at Britain's latitude, and the British National Grid is the standard coordinate system for mapping Great Britain. The tradeoff is that tiled layers have to match the projection, so I used GB Hillshade instead of the global World Hillshade layer.

## A limitation of this map

The map shows where the peaks are, but not how to reach them. There are no footpaths, parking areas, or difficulty ratings, which is the next thing a visiting hiker needs. At the park-wide view, hundreds of triangles also overlap in the central fells, so a single peak is hard to pick out until you zoom in.

## What I would do differently

I would add public footpaths and trailheads, for example from OpenStreetMap, and show the nearest parking area and route length in each fell's pop-up, so the map helps someone plan a hike instead of only admiring the peaks.

---

[Back to all projects](index.html)
