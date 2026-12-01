+++
date = '2026-11-28T18:46:30+02:00'
title = 'Customisable offline map service based on OSM data'
tags = ["blogpost"]
+++

# Working on a custom map pipeline from all open data

It's winter here in Germany, and where I live it shows its face not by powdering everything in beautiful white snow but rather as a mix of overcast, fog and a little sunshine. So naturally you start thinking about what to do when things get better again. For me at least, one of the things that comes to mind is going on a multi-day hiking trip and, although these days you can easily do this with just a smartphone, I like to carry a map and compass with me.

So the next step is to find a physical map of the area where you want to go. Now, depending on your destination, this might be very easy or a challenging task. I have been working with OpenStreetMap (OSM) data for many years, so it was a natural fit in my eyes. There are many different ways to visualise OSM data:

- focussing on [topography](https://opentopomap.org/#map=8/47.1187/10.2008)
- [cycling](https://www.cyclosm.org/#map=13/52.3721/4.9088/cyclosm)
- [hiking](https://wiki.openstreetmap.org/wiki/Hiking_maps)

You can see there are many options to choose from, but most are for online viewing only, or the info might be [outdated](https://wiki.openstreetmap.org/wiki/Hiking_maps). Now I don't want to promise too much. An OSM-based map will only ever be as accurate and up-to-date as we as a community make it to be, but I wanted to build a service I would want to use myself.

My first style of map is a minimalist approach. Only things relevant to navigation and minimal other data are rendered. Height data for contour lines comes from [Copernicus GLO-30](https://portal.opentopography.org/raster?opentopoID=OTSDEM.032021.4326.3).

- mountain / hill peaks
- power pylons
- tall buildings above TODO height level limit
- shelter (TODO osm filter)
- caves and springs / water sources (TODO osm filter)


Here are a few screenshots showing the first style:

1:50000 scale

![Mountainous overview](/adventuremap/1_50000_caves_peaks_water.png)

![High buildings](/adventuremap/1_50000_city_high_buildings.png)

1:25000 scale

![1:25000 detailed view](/adventuremap/1_25000_detailed.png)

The next styles are

- hiking
    - more relevant POIs labelled like supermarkets, camping grounds, bus/train stations, viewing points
    - in-depth trail difficulty labelling

- cycling
    - cycling infrastructure
    - special height profiles

The web interface is still under development but will offer customisable sections for your map and the ability to upload your own .gpx track.
