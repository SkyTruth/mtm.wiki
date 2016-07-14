## Tasseled cap classification

[https://code.earthengine.google.com/49d2c45820477c89e3fe7b530d1e4896](https://code.earthengine.google.com/49d2c45820477c89e3fe7b530d1e4896)

While the 0.51 NDVI threshold seems to be delivering good accuracy, I was curious about the potential for the tasseled cap manipulation to supplement this NDVI threshold (not replace, since NDVI is easily-defensible and well-understood.) The tasseled cap manipulation transforms the input band data by matrix-multiplying the bands by a defined, sensor-specific matrix. The result is a six-band image; three of the bands don't really describe any information and can be ignored. The other three bands describe "greenness", "brightness", and "wetness", so that in each band low values are pixels without those characteristics and high values are pixels exemplifying those characteristics. The tasseled cap algorithm is specifically designed for Landsat imagery and can be applied from LS 1 - LS 8.

My idea was to run the tasseled cap algorithm on an input greenest-pixel image to derive the three bands. Then, a set range for each band would help identify mine areas. Pixels falling within the respective ranges for each of the three bands would be considered mining. In other words, a mined pixel would fall into a certain range of greenness values, a different range of brightness values, and a different range of wetness values. Note that this requires specific ranges for each sensor, but that the ranges don't change for different years of images coming from the same sensor.

To derive the band ranges for LS5 and LS7 images, I subsampled mining locations identified from the Campagna dataset, choosing 1995 mines for LS5 and 2005 mines for LS7. I then used GEE to generate a histogram of greenness/brightness/wetness values falling within those identified mine borders, and downloaded the background data from that chart. Using that data, I calculated the average and standard deviation for each band, per sensor. As I currently have it (see the branch), I then defined the **range for each band as +/- 2 standard deviations from the mean**. I called a pixel a mine if its values for the three bands fell within each respective band range. Note, I haven't yet implemented this for LS8 since I would need a way to subsample range values from mines in those images.

Finally, I multiplied this tasseled cap classification by the NDVI classification in the current GEE script. In other words, areas left over both were under the 0.51 NDVI threshold _and_ were within the tasseled cap ranges. The resulting image closely replicates the image of just NDVI, so going through all this tasseled cap business may not be necessary. However, I might still play around with how to set the ranges. Moreover, using tasseled cap might be useful for determining reclaimed areas, so I don't think we should (yet) throw out this idea completely.

## Academic Paper Process
I've talked Matt/Emily and some other PhD students here about this. Here are some things to think about:

**What journal to target?**

The most well-known remote sensing journal is [_Remote Sensing of Environment_](http://www.journals.elsevier.com/remote-sensing-of-environment/), which does contain a fair amount of methods papers. If we go this route, though, we will also want to do some basic analysis (summary stats, maybe showing some change over time, etc.) to make it more than just methods. This and other related journals tend to be more focused on academic users, and of course are not open-access.

Alternatively, we could publish in an open-access journal, so that anybody using the dataset could also access the paper. While _[PLOS ONE](http://journals.plos.org/plosone/)_ is perhaps the most famous in this realm (and a viable option), I was also recommended to consider _[PeerJ](https://peerj.com/)_. Note that these aren't explicitly RS journals, but nevertheless they are usually well-regarded and have a large impact, since they are so readily available.

We should also be sure _not_ to target certain journals; for instance, I was advised against _International Journal for Remote Sensing_ since it has a reputation of poor editing.

Finally, we could also consider whether we have a specific "target audience" that we expect to use this data and methods. Obviously this will be a broad-ranging dataset, but if we cant think of some audience in particular we might want to focus on some specific journals read by people in that audience.

**Duke involvement**

Matt Ross (and Emily) will be willing to help write the paper; their contributions will mostly come from background information about coal mining in Appalachia, etc., and with editing the paper before submission.

Matt has also volunteered to help with some simple data visualizations via R / Shiny, since he now has a lot of experience with that. For instance, this might include some interactive web applications showing how mining came and went across the study extent.

If we publish with Duke researchers on board, that means we can get access to server space at Duke's library for hosting data, files, or other scripts. I'm not sure what sort of capability SkyTruth has in this regard, however, since it might be easier to just have you all host everything.

**Timeline**

I am only involved on this project through November at the latest, so my goal at least is to have a paper submitted by then. This will mean having our dataset approximately ready and validated by mid-August, with the paper submitted to the journal by the end of October (or possibly sooner if we do not opt for an open access journal.)

**Other Advice**

One PhD student told me this idea she has heard from her professor: "Write the abstract and make all the figures first, then write the rest of the paper." This makes sure that we are all agreed upon what to discuss in the paper, and makes the figures guide the paper. This should be relatively easy to accomplish since so much of our paper will be figure-based.

Most of our figures may be in supplemental material or might be online; i.e., we can only have a few static maps/charts for the actual paper. Nevertheless, those figures in the actual paper are very important since most people may not seek out a website or the supplemental material. So, we should be sure to spend some time working on those in-paper figures.

**Pricing** <span id="Pricing"></span>

Based off our discussion on Thursday, July 14, we are now interested in publishing in either _PLOS ONE_, _Environmental Science & Technology_ (via the open access route), or _Environmental Science & Technology Letters_ (also via the open-access route.) Here is how these compare (also included _PeerJ_ and _Remote Sensing of Enviroment_'s open access, for comparison):
* _PLOS ONE_: $1495; no page/figure limit

* _Environmental Science & Technology_ (Research Article): Need to publish in full (subscription) journal first (can't determine that price), and then an extra $3000 for immediate availability or $1500 for availability after 12 months; 7000 word limit (figures count toward that); extra $1000 if we want to put a Creative Commons license on it

* _Environmental Science & Technology Letters_ (Letter): see pricing information above; 3000 word limit (figures count toward that)

* _Remote Sensing of Environment_: $3800; unknown word count

* _PeerJ_: $695; unknown word count

So in sum, while it might be nice to go the formalized journal route, that's definitely going to cost much more than open access. That being said, if we wanted to go the formal route, perhaps submitting in _RSE_ might be better due to its lower cost.