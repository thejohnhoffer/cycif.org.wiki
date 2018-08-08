This page shows you how to write your own "exhibit" like the ones found on [CyCIF.org](https://www.cycif.org/data.html). An "exhibit" is a way to share CyCIF images to navigate in a web browser. An exhibit needs two authors:

1. The template author, who provides:
   - A grid of CyCIF images, each using several colorized markers
   - A colored legend labeling the markers in each image
2. The story author, who creates:
   - A series of written descriptions, each tied to a **"waypoint"**
   - A camera position, region-of-interest, group of markers, and name for each **waypoint**

Here, we'll show you how to write the stories. You'll see how to use the editor at CyCIF.org to move around the camera, highlight groups of markers, and select a region of interest. Once you know that, you can focus on writing the descriptions and the logic behind a series of waypoints in a story.

## Start with a blank slate

You can start with any template written specifically for the images in your exhibit, or you can download a template that we've named [`exhibit.yaml`](http://img.hoff.in/cycif/exhibit.yaml).

You can copy and rename this file for each exhibit you write. Each copy of the file stores a complete exhibit, with its own marker groups, stories, and waypoints. For now, you can save `exhibit.yaml` without changing the name.

## Add your own content
You can open the editor at this address: [https://www.cycif.org/osd-exhibit?edit](https://www.cycif.org/osd-exhibit?edit)

In the lower right, you'll find an editor with four icons. Click the editor's IMPORT icon:

![Click Icon to Import YAML](http://img.hoff.in/cycif/00.png)

Navigate to the folder containing `exhibit.yaml`, and select it from the list of files in that folder.

