## In progress --> Page Needs Additional Info

# Point Classification 
Three areas were identified with mining activity from Tita’s Mountain-Top Removal study. Tita’s Scene Extraction script was used to create greenest pixel composites, NDVIs, EVIs, and SAVIs for each mining area scene. The script creates the greenest pixel composites by collecting imagery of that area for the specified year, conducts an NDVI, and takes the highest NDVI value for each pixel and composites all those pixels into one image. This ensures that the resulting image has the best contrast between the greenest possible pixels (representing healthy vegetation) and any mining area. 
			
The three greenest pixel composites were then loaded into QGIS, along with the 3 sets of 300 points each that were randomly generated (using the “Random Points…” function in QGIS) over each of these mining areas. The result appears as: 

![](https://drive.google.com/a/skytruth.org/file/d/0B8jjk9fbm6tBdm9iZnVVTm9VOGM/view?usp=sharing)Figure 1. The 300 randomly generated points labeled “Alpha” overlaying the greenest pixel composite (SceneII, which corresponds to Alpha points) for the year 1984. The greenest pixel composite is a Red, Green, Blue composite._ 
			
Once the imagery and blank points are loaded into QGIS, “toggle editing” was selected for whatever set of points that were displayed (in this case it would be Alpha). Then the attribute table was opened, which has the fields: X, Y (coordinates), ID, and Class. Class is blank and the one which was edited. Next, a person zoomed in on every point and determined if it was overlaying a pixel with active mining (1) or no active mining (0). To ensure accurate classification, the NDVI of that scene was also imported, which appears as: 

![](https://drive.google.com/open?id=0B8jjk9fbm6tBMl84N2NtS0JiUFE)Figure 2. The points (Alpha) being classified overlaying an NDVI of Scene II. NDVIs have pixel values between -1 and 1, so they display as 1 band images._
				
The classification of the points depended on what pixel they overlay. If a point was over a bright white pixel in the greenest pixel composite, then it was classified as active mining but non-active mining otherwise. To ensure accuracy, the points were also compared over the NDVI. If a point overlay a very dark or black pixel in the NDVI then it was classified as active mining and non-mining otherwise. 
				
This was done for every scene for a total of 900 points. Then the attribute table for all three sets of points was copied into google sheets, along with the NDVI, EVI, and SAVI pixel values that every point overlayed. The resulting google sheet was used for statistical evaluation to determine the best NDVI threshold to use in our MTR classification script. 

(Screenshots are located @ Brady's Screenshots in Issues)




2. Separation and rasterization of Campagna's classification areas
3. Exporting classification images from our MTR classification script
