# Designing Exhibits

This page shows you how to write your own "exhibit" like the ones found on [CyCIF.org](https://thejohnhoffer.github.io/cycif.org/data.html). An "exhibit" is a way to share CyCIF images with a web browser. It's a two-step process to make an exhibit:

1. First, you need a template, meaning:
   - A grid of CyCIF images, each using several colorized markers
   - A colored legend labeling the markers in each image
2. Then, you write the stories, which each have:
   - A series of written descriptions, each tied to a **"waypoint"**
   - A camera position, region-of-interest, group of markers, and name for each **waypoint**

Here, we'll show you how to add stories to an existing template. You'll see how to use the editor at CyCIF.org to move around the camera, highlight groups of markers, and select a region of interest. Once you know that, you can focus on writing the descriptions and the logic behind a series of waypoints in a story.

## Start with a blank slate

You can start with a template written specifically for the images in your exhibit, or you can [download a template](http://img.hoff.in/cycif/exhibit.yaml) that we've named `exhibit.yaml`.

You can copy and rename this file for each exhibit you write. Each copy of the file stores a complete exhibit, with its own marker groups, stories, and waypoints. For now, you can save `exhibit.yaml` without changing the name. This is a text file that follows the rules of "yaml". Yaml lets you make lists and label things. Here is some yaml:

```yaml
what yaml can do:
  - make lists
  - label things
``` 

We wrote a list of two things yaml can do. That list is labeled `what yaml can do`.

The yaml in `exhibit.yaml` looks like this:

```yaml
Exhibit:
  Channels: []
  Images: []
  Layout:
    Grid: []
  Groups: []
  Stories: []
```

Instead of empty boxes like `[]`, the real file has lists of more labels (or more lists!). Whatever is written in place of all the empty boxes makes the exhibits different from each other. You only need to worry about the very last label:

```yaml
  Stories: []
```

We label the `Stories` at the very end of the file to make it easier for you to write the list of stories. For now, we'll actually open the web browser.

## Add your own content
You're reading this in a web browser, so can open the editor by clicking on this address: [https://thejohnhoffer.github.io/cycif.org/osd-exhibit?edit](https://thejohnhoffer.github.io/cycif.org/osd-exhibit?edit)

In the lower right, you'll find an editor with four icons. Click the editor's IMPORT icon:

![Click Icon to Import YAML](http://img.hoff.in/cycif/00.png)

Navigate to the folder where you saved `exhibit.yaml` (likely your downloads folder), and select it from the list of files in that folder. Once you open the file, you'll see there's nothing in the bottom-right pane. Open the editor by clicking the "EDIT" tab:

![Click Tab to Open Editor](http://img.hoff.in/cycif/01.png)

In the editor, you'll see four icons and two text fields:

![The Editor](http://img.hoff.in/cycif/02.png)

Now that you've opened the editor, you can write a new waypoint. This waypoint connects your custom name and description with a region of interest, a camera position, and a group of channel markers. In `exhibit.yaml`, the "Tumor Architecture" marker group is chosen by default. Click "T-Cells" to select the group of channel markers highlighting T-Cells:

![Pick group](http://img.hoff.in/cycif/03.png)

After you click, the images will update to show the new markers. Now, use your mouse, keyboard, touchscreen, or trackpad to zoom and move through the images until you find a camera position like this, which appears to show some FOXP3:

![Camera Position](http://img.hoff.in/cycif/04.png)

Return to the editor, and click the DRAW icon, which will then turn green like this:

![Draw Icon](http://img.hoff.in/cycif/05.png)

After clicking DRAW, you can click-and-drag over the images to select a region of interest like the rectangle shown here in green:

![Overlay](http://img.hoff.in/cycif/06.png)

Now, use the editor to add your own name and description to connect to the waypoint with the selected a marker group, camera position, and region of interest:

![Text Editing](http://img.hoff.in/cycif/07.png)

Finally, click the "COPY" icon here:

![Copy Icon](http://img.hoff.in/cycif/08.png?q=1)

Now, you have copied this text, which contains everything you've added to your waypoint:

```yaml
        - Name: My First Waypoint
          Group: T-Cells
          Description: |-
            # Impressive

            This is `FOXP3`
          Overlay:
            x: 0.1612
            y: 0.0324
            width: 0.0061
            height: 0.0028
          Pan:
            - 0.1606
            - 0.0358
          Zoom: 56.0858
```

## Save first waypoint

Open `exhibit.yaml` in a text editor, scroll to the bottom, and highlight everything below the `Waypoints` label: 

![Highlight Waypoint](http://img.hoff.in/cycif/09.png?q=1)

Then, hit "backspace" or "delete" to remove the placeholder waypoint. Take care that your cursor is now on the next line after the `Waypoints` label:

![Empty Waypoints](http://img.hoff.in/cycif/10.png?q=1)

Finally, you can hit "control-V" or "command-V" to paste your custom waypoint into the file. Your stories should now look like this:

```yaml
  Stories:
    - Name: Story
      Waypoints:
        - Name: My First Waypoint
          Group: T-Cells
          Description: |-
            # Impressive

            This is `FOXP3`
          Overlay:
            x: 0.1612
            y: 0.0324
            width: 0.0061
            height: 0.0028
          Pan:
            - 0.1606
            - 0.0358
          Zoom: 56.0858
```

Now, you can save `exhibit.yaml`, and you can return to [add more content](#add-your-own-content). If you import `exhibit.yaml` after saving with the custom waypoint, you will see the updated exhibit:

![Updated Exhibit](http://img.hoff.in/cycif/11.png)

## Save More Stories and Waypoints

You could repeatedly paste each new waypoint you copy to the end of the file. Doing so will simply add more waypoints to the first story. To actually add a new story, you can add these two lines to the end of the file:

```
    - Name: Your Story Name
      Waypoints:
```

Every waypoint you paste after those two lines will belong to the second story,  which will be named `Your Story Name`, or whatever name you write. You can repeat this process as often as you like to create as many stories and as many waypoints as you can imagine.

Here would be the structure of one story with three waypoints:

```yaml
    - Name: Story #1
      Waypoints:
        ...
        ...
        ...
```

Here would be the structure of three stories each with one waypoint:
```yaml
    - Name: Story #1
      Waypoints:
        ...
    - Name: Story #2
      Waypoints:
        ...
    - Name: Story #3
      Waypoints:
        ...
```

In these examples, you would replace each `...` with text that you paste from the exhibit editor.