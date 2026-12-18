---
description: 3D Modeling using Carbide Create Pro
---

# 3D Modeling from 2D Geometry

The optional Pro mode affords 3D modeling. The interface for this is quite straight-forward, but there are a number of options which quickly become combinatorially complex.

First, one has to have geometry which can be used as the basis for a 3D model — the 2D geometry will define the edges of what will be modeled:

![](<.gitbook/assets/image (36).png>)

Switch to the Model tab and select geometry and then choose Add Shape:

<figure><img src=".gitbook/assets/image (411).png" alt=""><figcaption></figcaption></figure>

which affords an interface for adding or subtracting a 3D area based on the selected geometry. One technique is to add the entirety of the stock:

![](<.gitbook/assets/image (53).png>)

So a Flat shape which has a height equal to the stock thickness which is Added (and one uses geometry which is the width and depth of the stock to arrive at:

![](<.gitbook/assets/image (119).png>)

Alternately, one can add only a median thickness which will afford a bit more flexibility, esp. if the design is to modeled proud of the surface:

![](<.gitbook/assets/image (35).png>)

With the surface which one wishes to work with defined, one can add or subtract shapes by selecting the geometry which defines them:

![](<.gitbook/assets/image (216).png>)

and setting parameters which will model as desired:

![](<.gitbook/assets/image (142).png>)

For any given shape, various parameters and options may be tried out --- the terminology used is typical of 3D modeling and may be easily looked up, or one may simply try variations until a desired result is achieved.

The possible shapes which may be added are:

* Round
* Angled
* Flat
* Cylinder

When adding a shape the angle used for the modeling may be specified.

Additionally the height may be limited, or not, or scaled to a specified dimension.

Each component may be named, and the type of the merge used for 3D modeling specified:

* Add
* Subtract
* Min
* Max
* Multiply (removed in 873, Equal is used instead)
* Equal

and lastly a Base Height may be specified which will result in the 3D modeling component having that height added beneath it if not present and calculated as starting at that base height.

It is also possible to import 3D models (STLs) or pixel images as textures/height/depth maps (PNG, JPEG, PNG, and TIFF).

Note that beginning in build 856 it became possible to project Engraving Toolpaths onto the 3D model.

## Flat

Adding flat shapes is quite straight-forward:

![](<.gitbook/assets/image (76).png>)

![](<.gitbook/assets/image (232).png>)

## Angle

Adding at an angle will attempt to angle the geometry up towards the specified height at the requested angle, modified by how the height is treated:

![](<.gitbook/assets/image (217).png>)

![](<.gitbook/assets/image (63).png>)

While subtraction simply reverses things:

![](<.gitbook/assets/image (48).png>)

## Round

![](<.gitbook/assets/image (19).png>)

Scaling height when adding can be useful to ensure that a particular elevation will be achieved by a given object:

![](<.gitbook/assets/image (32).png>)

![](<.gitbook/assets/image (24).png>)

Geometry may be modeled in 3D on top of existing objects:

![](<.gitbook/assets/image (150).png>)

![](<.gitbook/assets/image (29).png>)

Setting the Merge type to equal and the base height to where the top of the rounded form reaches will result in there being a level base for the text to be modeled from so that it isn't wrapped around the rounded form:

![](<.gitbook/assets/image (30).png>)

Similarly, one can subtract using the various modeling settings to arrive at:

![](<.gitbook/assets/image (17).png>)

![](<.gitbook/assets/image (283).png>)

![](<.gitbook/assets/image (154).png>)

## Angled

For the new Angled modeling feature see: [https://community.carbide3d.com/t/create-856-posted-to-beta/106220/79](https://community.carbide3d.com/t/create-856-posted-to-beta/106220/79)

## Cylinder

The new Cylinder modeling:

<figure><img src=".gitbook/assets/image (407).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (409).png" alt=""><figcaption></figcaption></figure>

allows one to model shapes which in previous versions would have been quite difficult:

<figure><img src=".gitbook/assets/image (410).png" alt=""><figcaption></figcaption></figure>

It is also possible to round off the ends with tangents suitably aligned/placed.

<figure><img src=".gitbook/assets/image (443).png" alt=""><figcaption></figcaption></figure>

## Toolpaths

Once one has a design completely modeled, one used 3D toolpaths to cut things out by selecting geometry to define where the cutting will be limited to, and applying a 3D Roughing and then one or more 3D Finishing toolpaths, usually using ball-nosed endmills in a progression of sizes from large to small.

Once a 3D model has been made, matching 3D toolpaths may be set up. There are two sorts of 3D toolpaths, Roughing:

<figure><img src=".gitbook/assets/image (402).png" alt=""><figcaption></figcaption></figure>

and Finishing:

<figure><img src=".gitbook/assets/image (403).png" alt=""><figcaption></figcaption></figure>

Note that the shape of the tool should be suited to that of the 3D Model and that sizes should _not_ be skipped. For more on Finishing toolpaths see: [https://community.carbide3d.com/t/using-successive-sizes-of-smaller-tooling-for-3d-toolpaths/99623](https://community.carbide3d.com/t/using-successive-sizes-of-smaller-tooling-for-3d-toolpaths/99623)

Further, it is possible for successive toolpaths to interact with the 3D model as cut by previous toolpaths. A new feature in 856 is "Project to 3D Model":&#x20;

<figure><img src=".gitbook/assets/image (401).png" alt=""><figcaption></figcaption></figure>

and for an overview of this new feature see: [https://community.carbide3d.com/t/create-856-posted-to-beta/106220/13](https://community.carbide3d.com/t/create-856-posted-to-beta/106220/13)

## Export PNG

This appears under the File menu:

<figure><img src=".gitbook/assets/image (435).png" alt=""><figcaption></figcaption></figure>

and affords the option of exporting the 3D model as a height/depth map where light/dark are mapped one to the other.

## Create outline vector

Early on, the afore-mentioned feature was used to allow creating outlines of elements at various heights by exporting the depth map, then re-importing it as a traced pixel image and adjusting the threshold so as to pick a specific feature height. Since then, this has been directly integrated into the application as a feature under the right-click menu for a given 3D component:

<figure><img src=".gitbook/assets/image (436).png" alt=""><figcaption></figcaption></figure>

It affords a dialog where one can set a threshold height:

<figure><img src=".gitbook/assets/image (437).png" alt=""><figcaption></figcaption></figure>

which allows one to use the Status Bar to determine the height of the model underneath the cursor, e.g., 10mm when at the center of the right-most circle:

<figure><img src=".gitbook/assets/image (438).png" alt=""><figcaption></figcaption></figure>

tracing at a height where that feature exists:

<figure><img src=".gitbook/assets/image (439).png" alt=""><figcaption></figcaption></figure>

then instantiates that outline:

<figure><img src=".gitbook/assets/image (440).png" alt=""><figcaption></figcaption></figure>

For additional tutorials see:

* [https://community.carbide3d.com/t/starting-with-2-5-d-carving/15168/](https://community.carbide3d.com/t/starting-with-2-5-d-carving/15168/)
* [https://community.carbide3d.com/t/trial-ver-432-3d-carving-not-finding-much-info-other-than-a-star/16190](https://community.carbide3d.com/t/trial-ver-432-3d-carving-not-finding-much-info-other-than-a-star/16190)
* [https://community.carbide3d.com/t/vcarve-pro-wide-flutes/18942](https://community.carbide3d.com/t/vcarve-pro-wide-flutes/18942)
* [https://community.carbide3d.com/t/carbide-create-pro-3d-tutorial-small-game-board-piece/18456](https://community.carbide3d.com/t/carbide-create-pro-3d-tutorial-small-game-board-piece/18456)
* [https://community.carbide3d.com/t/3d-model-creating-a-ramp-object/22423](https://community.carbide3d.com/t/3d-model-creating-a-ramp-object/22423)
* [https://community.carbide3d.com/t/carbide-create-pro-wavy-flag/16974/15](https://community.carbide3d.com/t/carbide-create-pro-wavy-flag/16974/15)
* [https://community.carbide3d.com/t/modeling-a-bowl-in-carbide-create/30993](https://community.carbide3d.com/t/modeling-a-bowl-in-carbide-create/30993)
