## Summary

For a game you can use artificial terrain or - as I did - use a real terrain to save the work of designing your heightmap. You can use that for other application than games though we'll consider some aspects of a walkable terrain.

## Get the data

There is a tutorial that shows how to fetch elevation data from the USGS at [http://www.gandraxa.com/digital_elevation_models.aspx] [1] . Look for an area that suits your needs and download the data in signed short (BIL) format. I took roughly one to one and a half degree which resulted in a 7.2MB compressed download. The BIL file is 37MB and the data is organized in 5400 columns and 3601 rows. Even outside of the US I got a one-second resolution (may be interpolated).

The download pack consists of several files but what we really need is just the BIL and the HDR file. The BIL consists the height data in signed short and the HDR tells you some details about the data you fetched.

This is the HDR file I got: 




[1]: [http://www.gandraxa.com/digital_elevation_models.aspx] "http://www.gandraxa.com/digital_elevation_models.aspx"