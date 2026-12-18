---
description: Drawing in 2 dimensions to make 3 dimensional parts
---

# 2D Drawing

As noted previously, before one can make a part, one must define the geometry of the design. This is done using classic geometric constructs, and possibly curves defined mathematically (but usually drawn up in a CAD or Bézier curve drawing program). We will use Carbide Create as a specific example (available from: [https://carbide3d.com/carbidecreate/](https://carbide3d.com/carbidecreate/) — note that some features may only be available in the current beta: [https://carbide3d.com/carbidecreate/beta](https://carbide3d.com/carbidecreate/beta) (if there is an open beta currently in testing) and that there are older, unsupported versions at: [https://carbide3d.com/downloads](https://carbide3d.com/downloads), but the concepts would apply to any CAD or vector drawing program and will be explored first.

<figure><img src=".gitbook/assets/image (412).png" alt=""><figcaption></figcaption></figure>

Carbide Create has two or three panes (Design, Toolpaths, and in Pro mode, Model). As with most drawing tools, there are menus for commands or different program functions/states, a palette of tools, and a work area, which includes a graphical representation of the "Stock" which is the material which will be cut away to make a design or part, and on the Stock there may be lines for a grid which may be re-sized or hidden. The initial view has no objects which may be manipulated, these may be added as described below. Later versions add a pair of rulers around the drawing area and a status bar.

Like most graphical applications there is a standard set of menus, **File** which allows making new files, opening existing files, saving the current file, or exporting geometry as an SVG file, or in Carbide Create Pro, exporting the 3D model as a PNG file, printing the vector design (note that such a print may be used to make a PDF), or to quit the application. The **Edit** menu affords various copy and selection options, Undo and Redo, (note that while there is a command for Show Layers, that pane is persistent in current versions), as well as access to the Tool Database or to Select Post Processor. The **View** menu controls the view of the drawing area, as well as enabling or disabling Snap to Grid (keyboard shortcut for turning this on/off is F4) and High Resolution Simulation.&#x20;

Note that since Carbide Create is a cross-platform application (Mac OS and Windows) there are certain differences in the menu structures and keyboard shortcuts typical to such applications. Windows has a **Help** menu with About, Register, and Help options, while the Mac OS version has a Carbide Create menu with **About Carbide Create**, and a **Help** menu with Register, Help, and so forth. The Mac OS will use the command key for keyboard shortcuts where appropriate, while the Windows version will use the ctrl key. To minimize cross-platform differences, the shift key is normally used as a modifier (as opposed to a alt/option).

The interface in Carbide Create is contextual, so certain commands will only appear when nothing is selected, while parameters will be shown only when a single object is selected, while still others only show when multiple objects are selected and may have further requirements for usage such as the objects overlapping or intersecting.

## Points

The most basic geometric construct as noted by Euclid in [_Elements_](https://mathcs.clarku.edu/~djoyce/java/elements/elements.html)_:_ [_Book I_](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/bookI.html)_:_ [_Definition 1_](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/defI1.html) is a point in coordinate space (most CAD tools and vector drawing applications use Cartesian coordinates, see: [https://gamemath.com/book/cartesianspace.html](https://gamemath.com/book/cartesianspace.html)) ― some CAM tools allow one to assign a drilling operation at a point, but many vector editors disallow a point as an individual stand-alone entity, instead, they are used as a building block for everything else. Carbide Create does _not_ allow the creation of single points, so one would create a circle to define the perimeter of a hole which one wished to machine, or the center of which would define the point at which one wished to drill (see below).

Points of course will be used to define the Cartesian X, Y coordinates of all geometry in the design. Toolpaths and 3D modeling will then allow specifying Z, extending this into the third dimension. Note that in some circumstances the term “Node” will be used for a point. Another term is “Control Handle” (or just Handle).

## Lines

Straight lines are a fundamental building block of vector drawing and are of course defined as the shortest distance between two points (Euclid’s _Elements: Book I:_ [_Definitions 2–5_](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/bookI.html#defs)). Some CAM tools (including Carbide Create) will allow one to assign various toolpaths to lines, and if not directly on the line, the offset will be determined by which point is the origin and which is the final point (which is to say, the path direction) and whether the offset is to the left- or right-hand of the path direction. Carbide Create allows one to draw lines as unclosed paths, by choosing either the Polyline or Curve tool:

<figure><img src=".gitbook/assets/image (413).png" alt=""><figcaption></figcaption></figure>

clicking at the beginning (as well as if desired, intermediary) and end points:

<figure><img src=".gitbook/assets/image (414).png" alt=""><figcaption><p>Carbide Create drawing line with Polyline tool.</p></figcaption></figure>

and then clicking on **Done** (Note that returning to the first point will also complete the Polyline or Curve as a closed path). Note that open lines on the default (black) layer in Carbide Create will be indicated by being magenta when not selected, as opposed to the black of closed paths. Paths which are on layers which have an assigned color other than black will be drawn in that color without consideration for open or closed status. The current selection is drawn in orange, and if there is more than one element/group selected, the most recently added will be considered the Key Object which will be indicated by being drawn with a dashed highlight. If a single object is selected it is necessarily the Key Object and highlighted by being both orange and dashed.

Open **Polylines** (or **Curves**, see below) have limited functionality in terms of Toolpaths in Carbide Create, since they may only be used with Contour toolpaths. Usually, one will work with closed paths, since they define regions which one may then assign suitable toolpaths to. There are commands for editing Polylines when selected in addition to the normal transforms (see below) ― since the edits possible are a subset of those for the Curve tool, and the editing interface makes it possible to convert a polyline into a curve, this is discussed in the **Curve** tool section below.

Lines will be used to define Rectangles (which may be squares) and regular Polygons as described below.

Note that it is important that a given element not cross back upon itself, or have unintentional superimposed/repeated sections — the latter is of especial concern for imported files and can cause the automatic joining of elements in a DXF to become problematic, as well as interfering with the calculation of toolpaths. If a given toolpath does not function as expected, edit it and then select the vectors associated with it to determine what is being used and adjust/edit/update as necessary.

## Arcs

Many CAD programs will allow the definition of arcs since they are the most basic and elemental of non-linear forms. Arcs may be specified in several ways — an origin point, end point, and a point of rotation are typical. Carbide Create does not have an arc tool, but they may be made using Node Editing or Trim Vectors or Boolean operations as parts of circles and geometry based on circles (segments and so forth), as fillets when rounding the corners of a rectangle (see below), or drawn using the **Curve** tool (see below), or arrived at by Node Editing a circle or other object, though since they are represented as either Curves or Polylines will necessarily be approximations of an actual arc of a circle.

## Polylines

Polylines are made up of multiple points describing lines and may either be open or closed as noted above. Note that there are multiple ways to represent a given figure, and the capabilities and interface options will be different based on how it was created (so long as it has not been edited). For example, a square may have corner options if drawn using the **Rectangle** tool and may be scaled, changed to a rectangle by altering one dimension parameter or other, but if drawn with the regular **Polygon** tool, may be changed into another polygon or resized proportionally, and if drawn using the **Polyline** or **Curve** tool may only be resized proportionally (or asymmetrically by dragging or unchecking the Keep Proportions checkbox) or Node-Edited (which are possible with the other creation options).

Note that when drawing a Polyline (or Curve, see below), if one wishes an open/unclosed object, when one is finished drawing, tapping the Enter key will close the dialog as Done.

### Open Paths

As noted above, open paths are indicated by being magenta when on the Default layer and not selected. They may be made up of lines, arcs, curves, or some combination thereof. Toolpaths may be assigned to open paths, and the directionality will determine any offset if needed for a toolpath (as well as setting Climb vs. Conventional in CAM tools which afford that option). Open paths are necessarily limited in the toolpaths which may be assigned, and it will typically not be possible to assign any but the most basic of operations to them. In Carbide Create, open paths may be converted to closed by using the **Join Vectors** command (see Curve Editing below) and it is also possible to combine two (or more) open paths drawn in Carbide Create into a single path, open or closed.

Note that in build 527 Carbide Create gained a feature for adding all open paths to the current selection: [https://blog.carbide3d.com/2021/carbide-create-527/](https://blog.carbide3d.com/2021/carbide-create-527/)

Edit | Select... | Select Open Vectors

<figure><img src=".gitbook/assets/image (359).png" alt=""><figcaption></figcaption></figure>

### Closed Paths

**Closed Paths** meet back at the point of origin and open up additional operations in Carbide Create and most other CAM tools. In Carbide Create they are indicated by being black when on the Default layer and not selected. In Euclid’s _Elements: Book I:_ [_Definition 13–14_ ](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/defI13.html)they are described as a defined boundary comprising a figure. Like to **Open Paths**, they may be made up of lines, arcs, curves, or some combination. Often applications will have especial support for regular polygons, allowing their creation or definition quickly and efficiently. Carbide Create has specific support for **Circles**, **Rectangles** (which may be squares), and Regular **Polygons**.

#### Circles

Circles are defined in Euclid’s _Elements: Book I:_ [_Definition 15–17_](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/defI15.html) as a plane figure with one line equidistant from a point, _c.f._, [_Book III_](https://mathcs.clarku.edu/~djoyce/java/elements/bookIII/bookIII.html). In Carbide Create one draws circles from the inside out, clicking first at the center point, then on a point at the perimeter to define the radius (and by extension, diameter):

<figure><img src=".gitbook/assets/image (360).png" alt=""><figcaption><p>Carbide Create drawing a circle.</p></figcaption></figure>

Note that in 810 and later it is possible to shift-click to create a circle from edge-to-edge.

Note that the **Done** button allows one to cancel out of the circle drawing mode.

Note that Circles, as other shapes made with tools specific to a shape such as Rectangles and regular Polygons have a center point in addition to their cardinal nodes, and midpoints at the intercardinal directions.

In Carbide Create, circles are defined as four Bézier curves (as opposed to using arcs) which is necessarily an approximation of a perfect circle, but one with an error so small as to not matter for practical purposes. Researching the math involved in this differentiation is left as an exercise for the interested reader.

One feature of circles in current versions of Carbide Create is that they will not be rotated when used for a Circular Array even if the checkbox for this is checked. A work-around for this is to put one node on a grid point, go into Node Edit mode, move the node, then move it back, (or nudge it back and forth using an arrow key) converting the Circle into a Curve object which describes the same geometry as the original circle, but which is no longer described by its radius.

Note that in build 527 Carbide Create gained a feature for adding circles which are within a certain size range to the current selection: [https://blog.carbide3d.com/2021/carbide-create-527/](https://blog.carbide3d.com/2021/carbide-create-527/)

Edit | Select... | Select Circles

![Carbide Create dialog for Select Circles](<.gitbook/assets/image (2) (1) (1) (1).png>)

One may select the minimum and maximum diameter for adding circles to the current selection which will include circles drawn with the native circle tool, circles drawn as Bézier curves, and polylines which approximate a circle.

#### Rectangles and Squares

Named as quadrilaterals in Euclid’s _Elements: Book I:_ [_Definition 19_](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/defI19.html), rectangles have a specific tool for their creation; squares may be defined by making height and width equal, and in Carbide Create rectangles have a corner feature which other shapes do not.&#x20;

<figure><img src=".gitbook/assets/image (416).png" alt=""><figcaption><p>Carbide Create drawing a rectangle.</p></figcaption></figure>

Carbide Create draws from corner-to-corner by default in 830 and later, but will draw from center-to-corner when one holds the shift or control (or command) keyboard modifier.

In the same fashion as other shapes which have specific support in Carbide Create, rectangles will have a center point which may be interacted with, as well as a midpoint along each side.

### Polygons

Drawing programs often have support for regular polygons, as does Carbide Create. As with other objects in Carbide Create, Polygons are drawn from the center point out, unless the Shift modifier key is held which allows drawing Corner-to-Corner:

<figure><img src=".gitbook/assets/image (361).png" alt=""><figcaption><p>Carbide Create drawing a hexagon.</p></figcaption></figure>

Once drawn, they may be adjusted in their dimensions, and for their number of sides, see below.

In common with circles and rectangles, regular polygons will have a center (necessary since they are defined by radius) as well as a midpoint for each segment which may be interacted with.

### Parameters

The most basic change is simply selecting an object and modifying dimensions, but other properties and features may be available.

#### A Note on Dimensions

In Carbide Create, either inches or millimeters may be selected as the unit for measurement under Job Setup.

In v7, it becomes possible to enter dimensions as calculations, so typing 2\*2= will result in the dimension being set to 4 using the current units.

It is also possible to enter dimensions in terms of specified units (naturally, numbers entered without a specified unit are assumed to be in the current coordinate system, but note that that will change the dimension if the units assigned to the project are changed for such calculations which are persistent, e.g., Toolpath Max Depth), so if in metric mode, typing 1in= will result in the dimension being set to 25.4mm, while in Imperial (inches) mode, typing 25.4mm= will result in the dimension being set to 1in, and similarly, specifying a formulae using such units is advised as best practice.

It is also possible to reference the current Stock dimensions:

* h == Stock Height
* w == Stock Width
* t == Stock Thickness

using those letters (note that they are not case-sensitive, so _H_, _W_, and _T_ may be used as well) when using an expression which may be evaluated using the = key, so typing _t_= will result in the dimension being set to the current thickness, or typing _t_ will leave the dimension set thus when setting up or editing a toolpath, and will dynamically update the dimension when stock thickness is changed for toolpaths. Mathematical expressions may also be used thus, so half the thickness may be referenced using _t_/2.

See: [https://community.carbide3d.com/t/how-to-use-the-height-width-and-thickness-variables-in-a-design/61155](https://community.carbide3d.com/t/how-to-use-the-height-width-and-thickness-variables-in-a-design/61155)

#### Circle Parameters

For a circle, the size parameter adjustment may be done in terms of its overall size using the **Resize** tool, or by adjusting its **Radius**:

<figure><img src=".gitbook/assets/image (417).png" alt=""><figcaption><p>Carbide Create modifying circle parameters.</p></figcaption></figure>

#### Rectangle Parameters

Rectangles may also be modified in their dimensions, but one is not limited to a regular square, **Width** and/or **Height** may be specified separately:

<figure><img src=".gitbook/assets/image (418).png" alt=""><figcaption><p>Carbide Create modifying rectangle parameters.</p></figcaption></figure>

Note that in addition to the dimensions, one may change the shaping/appearance of corners. The possible options are:

![Carbide Create corner treatments.](.gitbook/assets/carbidecreate_corner_treatments.png)

* _Square_ (the default shown above)
* _Fillet_ (rounded corners which allow applying an arc to a given corner)
* _Chamfer_ (45-degree angles)
* _Flipped fillet_ (quarter circles removed from corners)
* _Dogbone_ (placing a circle up against the corner so as to ensure that after cutting with a round endmill a part with a right-angle corner will still fit)
* _Tee_ (placing a semicircle at a corner to ensure that a part with right-angle corners will still fit ― note that orientation may not be specified, but by adding the feature, then rotating the part, this may be controlled)

Once a corner treatment is specified, one may set its dimension in terms of the radius/diameter/distance from the corner:

<figure><img src=".gitbook/assets/image (419).png" alt=""><figcaption><p>Carbide Create modifying Rectangle corner parameters.</p></figcaption></figure>

#### Polygon Parameters

Polygons may be adjusted for Radius (since only regular polygons are supported, only one measurement need be specified) and number of sides:

<figure><img src=".gitbook/assets/image (420).png" alt=""><figcaption><p>Carbide Create modifying Polygon parameters.</p></figcaption></figure>

## View

It is possible to zoom in/out using the scroll wheel on a mouse, or by using pinch gestures on a trackpad. There are also three commands, two of which have keyboard shortcuts which control the view:

* Fit to Job — f — this sets the view to encompass the entire stock area and any elements which extend beyond it
* Fit View to Stock (this is in the View menu only) — sets the view to the Stock area
* Fit View to Selection — ctrl/command f — zooms in/out to the currently selected object

In the absence of traditional scroll bars, panning may be done by right-click dragging.

## Text

Not geometry, but many drawing and CAD programs allow setting text. Carbide Create affords this:

<figure><img src=".gitbook/assets/image (362).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (363).png" alt=""><figcaption></figcaption></figure>

Text objects are limited to a single line of text in Carbide Create, and one may select the font from among those outline (OpenType or TrueType format) fonts installed on the computer Carbide Create is running on, selecting Bold and or Italic (which will be applied if the appropriate font variation is installed on the system), setting the Font Height, modifying the Spacing and setting the Alignment.

When initially selected, a text object will not bring up the properties of the Text tool. It is necessary to either select the Text tool to access these properties, or to double-click on the text object.

Note that in Build 884 it became possible to edit the font list and to hide fonts:

<figure><img src=".gitbook/assets/image (441).png" alt=""><figcaption></figcaption></figure>

It is also possible to convert text to curves using the button, "Convert to Curves" — once converted to curves, the underlying geometry may be manipulated. See: [https://carbide3d.com/blog/merging-script-fonts-in-carbide-create/](https://carbide3d.com/blog/merging-script-fonts-in-carbide-create/)

Another option is to set the text on an arc, rather than all in a straight line. When doing so, alignment may be used to control where on the arc the text will appear:

<figure><img src=".gitbook/assets/image (364).png" alt=""><figcaption></figcaption></figure>

which has one checkbox to enable it, and another to move the text to the bottom:

<figure><img src=".gitbook/assets/image (365).png" alt=""><figcaption></figcaption></figure>

and two controls, one which allows setting the center for the arc, the other for where the text is aligned against. Using the shift key when dragging will move both controls in unison.

If more than one line of text is needed, they may be created/positioned using the Linear Array feature described below.

## Measurements

Some CAD and drawing programs include a measurement tool. Carbide Create added one in v7:

<figure><img src=".gitbook/assets/image (366).png" alt=""><figcaption></figcaption></figure>

Click on the two points which one wishes to measure to/from:

<figure><img src=".gitbook/assets/image (367).png" alt=""><figcaption></figcaption></figure>

and the coordinates of the two points, the distance between them, and the angle between them will be displayed.

As an alternative to this, a line may be drawn, and when selected will afford the size and the X- and Y- dimensions.

## Selection

There are multiple ways to select objects:

* click to select — this will select a single object
* shift click to add (or remove) an object from the current selection
* click-drag — this will make a selection of the objects within the drag-rectangle — note that there are two directions to drag, and they are meaningful: down is selective and will only include objects completely within the drag-rectangle, while up is promiscuous and will include any object partially or wholly within the drag-rectangle
* menu entries to select object according to certain criteria such as Edit | Select All which will select all objects

Note that when selecting there are certain special points which may be used for selection or snapping, and which will afford useful options for precision movement and placement:

Circles, Rectangles, and regular Polygons afford the option to select the center in addition to the cardinal points/nodes and midpoints:

<figure><img src=".gitbook/assets/image (368).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (369).png" alt=""><figcaption></figcaption></figure>

Rectangles and regular polygons will allow the use of midpoints along the edges:

<figure><img src=".gitbook/assets/image (370).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (371).png" alt=""><figcaption></figcaption></figure>

## Transformations

Geometry may be adjusted in a number of ways:

* Moved to a different location in the drawing area
* Resized or scaled to a different size/proportion
* Rotated
* Flipped along an axis (Carbide Create affords tools for horizontal and vertical)
* Aligned, either to another piece of geometry or the defined Stock

Another option which drawing programs may afford is offsetting ― this is especially important for Carbide Create since it allows one to adjust the geometry in terms of the radius or diameter of the endmill (see below). Naturally, a selected object may be deleted, either by pressing the Delete (or Backspace) key, or using the cut (ctrl/command x) command to remove it from the drawing area and copy it into memory.

It is also possible to edit objects as noted below.

### Move

When selecting geometry in Carbide Create and selecting **Move**, the X and Y coordinates may be entered, and the reference point selected from the proxy point (indicated by the highlighted/selected circle), and will move the object so the referred corner is at that point when the Apply button is pressed (the dialog may be cancelled by selecting Done):

<figure><img src=".gitbook/assets/image (372).png" alt=""><figcaption></figcaption></figure>

Naturally, objects may be simply selected and moved directly. In Build 884, holding down shift while dragging will constrain movement to horizontal or vertical.

### Resize

In addition to moving, geometry may also be altered in size. Selections may be scaled symmetrically using the hollow square drag handles at the corners or by using the numeric interface ― midpoints of the selection marquee afford asymmetric scaling by dragging instead (this is a simple way to create an ellipse/oval) and later versions add a checkbox, "Keep Proportions" which makes it possible to scale asymmetrically numerically (note that drag-scaling will snap to the grid and can afford a similar precision):

<figure><img src=".gitbook/assets/image (373).png" alt=""><figcaption></figcaption></figure>

### Rotate

Objects may be rotated. This is often useful for decorative designs, and, may be required to control part orientation when cutting or doing mechanical design, or to adjust for orientation of T-bones. Note that for some objects it may be better to alter their size rather than rotating them by 90 or −90 degrees in certain programs if the rotation operation should change the objects into Curve objects, removing the ability to interact with their formal parameters.

See also the **Circular Array** tool below.

### Mirror

Objects may be mirrored (flipped) horizontally or vertically. Useful for decorative designs, it also allows (for instance) the creation of reversed geometry for creating stamps or printing blocks or branding irons or creating a mirror of a part for cutting it as an inlay, or cutting a part from the bottom orientation.

### Align

Most, if not all CAD and design tools allow an option for aligning one or more objects. Typically, if only one object is selected, the alignment is against the drawing area, in the case of Carbide Create, against the Stock. Alignment affords precision, and control, especially when one is using Rotation.

In Carbide Create, if multiple objects are selected and stock is not used to align against, the alignment will be against the key object (indicated by being drawn with a dashed highlight).

### Spacing

Another option for alignment is to space elements horizontally or vertically. This was added to Carbide Create in the 760 build:

<figure><img src=".gitbook/assets/image (338).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (339).png" alt=""><figcaption></figcaption></figure>

or for vertical:

<figure><img src=".gitbook/assets/image (340).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (341).png" alt=""><figcaption></figcaption></figure>

### Offset Path

Geometry may be selected and offset, either to the inside or outside:

<figure><img src=".gitbook/assets/image (404).png" alt=""><figcaption></figcaption></figure>

When offsetting paths to the outside in Carbide Create, by default corners are rounded off to match the distance specified as a radius. This allows one to instantiate as geometry the path which would be assigned to an endmill when cutting out a shape.&#x20;

Note that in Build 847 the Offset operation gained the ability to delete originals and to rebuild the offset geometry as Beziér curves and Build 874 added several additional checkboxes:

* Delete Original — only the new offset geometry will be left after clicking Apply
* Process Separately — note that checking this box will remove the consideration of the inside/outside relationship, so that the side to which the operation is done will be consistent for all elements
* Output Bezier — rather than a Polyline, a Curve object will be returned
* Square Corners — when offsetting to the outside, rather than the default rounding, square or sharp corners will be preserved/returned

### Boolean Operations

Booleans allow for the modification of geometry using existing geometry. Named for the British Mathematician George Boole: [https://www.britannica.com/biography/George-Boole](https://www.britannica.com/biography/George-Boole), they result in new figures based on a logical interaction of two or more figures, so the interface for them only appears when two or more objects are selected (the green indicates the geometry which will be produced by the operation, the black what is used and which is normally replaced by the result):

<figure><img src=".gitbook/assets/image (421).png" alt=""><figcaption></figcaption></figure>

Depending on the selection, Carbide Create affords the following Boolean operations:

* **Union** ― the current selection (two or more objects) will be added together, creating a new object which is the outermost perimeter of the selection. Note that there are additional representations of this operation described as "Weld" and "Smart Weld" which handle multiple objects slightly differently — use the preview to determine which arrives at the desired goal — if none do, consider using Region Builder, or for greatest control Trim Vectors and the Join Vectors operation (see below)&#x20;
* **Intersection** ― only available when two objects are selected, the new object will be that area included within both objects
* **Subtraction** ― the key object (indicated by a dashed highlight) will be removed from each of the other object(s) in the selection in the default version. Note that there are two icons for this to toggle the Key object as described below.&#x20;

Note that in most programs, the selection is modified, so if the original geometry will be needed after, it may be necessary that the objects be duplicated in alignment with the originals (but see the checkbox option below).&#x20;

<figure><img src=".gitbook/assets/image (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

Further note that for the Boolean Subtraction option there are two implementations which may be chosen from:

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Subtract A-B</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Subtract B-A</p></figcaption></figure>

which allow either possibility regardless key object selection.

Note that Carbide Create does afford two checkbox options:

* Keep Original Vectors (which removes the need to duplicate and align before the operation)
* Group Output (which avoids the need to do so after)

If a given operation does not have the desired result, undoing it in older versions of Carbide Create will change which object is the current key object (indicated by a dashed highlight) ― reattempting the operation would then do so based on that new aspect of the selection with different results than previously if applicable to the operation. In current versions it will be necessary to recreate the selection, but the blue preview and bar of operation types and sub-types should allow one to get exactly the desired result (if possible with the current selection and implementation of Boolean operations).

## Curves

Curves are available in most vector drawing programs, and when present may be defined in several ways.

### Bézier Curves

The most common is Bézier curves ([https://en.wikipedia.org/wiki/B%C3%A9zier\_curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)), named for the automotive designer Pierre Bézier, which are defined by an on-curve point (the origin), a matching off-curve point, and an additional off-curve point paired with the ultimate (ending) on-curve point. Carbide Create uses Bézier curves in its Curve tool. Note that points are termed as Nodes in the various Curve tool options. Another term used for them is "handle" [https://wiki.wordsoftype.com/en/entry/handle](https://wiki.wordsoftype.com/en/entry/handle).

To create a curve, select the Curve tool, then click or click-drag where one wants on-curve points (clicking creates sharp nodes, click-dragging creates smooth nodes, with the click placing the on-curve node, and the drag-release determining the position of the off-curve nodes ― either smooth or sharp nodes may be changed to the other, see below):

<figure><img src=".gitbook/assets/image (422).png" alt=""><figcaption><p>Carbide Create drawing curve.</p></figcaption></figure>

#### Open or Closed Paths

Once a Curve (or Polyline) is created it may be either open (indicated by being magenta when not selected) and made by clicking Done in the Curve tool, or closed (black) which is done by clicking on the initial point or continuing that click as a drag to define the positioning of the off-curve nodes. Open paths may be closed using the **Join Vectors** command:

<figure><img src=".gitbook/assets/image (423).png" alt=""><figcaption><p>Carbide Create closing curve using Join command.</p></figcaption></figure>

Note that the beginning and ending nodes will be connected as directly as possible:

<figure><img src=".gitbook/assets/image (424).png" alt=""><figcaption><p>Carbide Create curve closed using Join command.</p></figcaption></figure>

and it may be necessary to adjust the curve if the path crosses itself.

As of Carbide Create build 627 it is possible to change a closed path to an open path by right-clicking and using the Cut Vector command while in Node Edit mode (see below). Note that often, rather than an open path, one wants a closed path which describes the region which would cut with an open path — it is possible to use Boolean operations to create a closed geometry which describes where one wishes to cut: [https://community.carbide3d.com/t/deleting-line-help/32956](https://community.carbide3d.com/t/deleting-line-help/32956)

#### Principles for Bézier Curves

Bézier Curves should be drawn following some basic principles unless a design dictates otherwise:

* on-curve nodes should be at extrema (north/south (top/bottom), or east/west (left/right)) and at points of inflection (where a shape changes direction, such as at the middle of an _S_ curve)
* curves are smoothest when off-curve nodes follow the “Rule of 30” and are approximately one-third (\~30 percent) of the distance towards the next on-curve node

#### Node Edit Mode

The underlying points of geometry may be modified by selecting it and choosing **Node Edit** Mode:

<figure><img src=".gitbook/assets/image (425).png" alt=""><figcaption><p>Carbide Create Node Edit Mode.</p></figcaption></figure>

As noted above, geometry is made up of lines and/or curves which are bounded by on-path nodes, and for curves, have a pair of off-path nodes which determine how the curve is drawn.

When in Node Edit Mode it is possible to:

* reposition a selected on-path node by either dragging or nudging one grid distance via the arrow keys (shift will reduce the movement to 1/10th that dimension)
* add an on-path node by right-clicking on a part of the path which does not have nodes and choosing _Insert Node_ — keyboard shortcut _i_
* delete an on-path node (when it is selected) by right-clicking and choosing _Delete Node_ — keyboard shortcut _d_ for the currently selected node(s)
* set one or more nodes to be smooth (indicated by a circle) by selecting and then right-clicking and choosing _Set Smooth_ or using the keyboard shortcut _s_ for the currently selected node(s)
* set one or more nodes to be sharp (indicated by a square), retracting the associated off-curve nodes by right-clicking and choosing _Set Sharp_ or using the keyboard shortcut _v_
* set one or more nodes to cusp (indicated by a diamond), setting the off-curve nodes to project at an angle, allowing them to be dragged asymmetrically by right-clicking and choosing _Set Cusp_ or using the keyboard shortcut _u_
* cut open a path (which will convert a closed path to an open one) by right-clicking and choosing _Cut Vector_ or using the keyboard shortcut _c_ note that it is possible that such a separation will remove a portion of the geometry from the current selection requiring that it be added back to the selection
* reverse the direction of the vector underneath the mouse _r_

Off-path nodes (indicated by small, filled circles) may be dragged to reshape the sections of curves associated with smooth or cusp nodes, in some applications by holding the Alt (Option) key, dragged without affecting the other off-path node for the associated on-path node creating a sharp node and/or asymmetry. All of this is explained in the sidebar when in Edit Nodes mode:

<figure><img src=".gitbook/assets/image (405).png" alt=""><figcaption></figcaption></figure>

A further feature is "Check Cutter Access" (also available separately) which allows interactive checking of whether a tool of a particular size will fit inside geometry:

<figure><img src=".gitbook/assets/image (442).png" alt=""><figcaption></figcaption></figure>

A forum post on using Curves in Carbie Create:

{% embed url="https://community.carbide3d.com/t/how-to-draw-curved-lines/86105" %}

For the underlying mathematics see the video:

[https://www.youtube.com/watch?v=aVwxzDHniEw](https://www.youtube.com/watch?v=aVwxzDHniEw)

#### Corner Tool

Version 633 of Carbide Create adds a Corner Tool:

<figure><img src=".gitbook/assets/image (374).png" alt=""><figcaption></figcaption></figure>

which allows one to modify corners to have a specified radius:

<figure><img src=".gitbook/assets/image (375).png" alt=""><figcaption></figcaption></figure>

only angles which will admit a portion of a circle of the specified radius will be eligible:

<figure><img src=".gitbook/assets/image (376).png" alt=""><figcaption></figcaption></figure>

c.f., the Fillet All tool.

#### Trim Vectors

A frequent feature in CAD programs is the ability to trim overlapping vectors which was added in version 636:

<figure><img src=".gitbook/assets/image (377).png" alt=""><figcaption></figcaption></figure>

which allows one to remove segments as defined by intersection:

<figure><img src=".gitbook/assets/image (378).png" alt=""><figcaption></figcaption></figure>

![](<.gitbook/assets/image (67).png>)

Once trimmed, the geometry will necessarily become one or more open paths:

![](<.gitbook/assets/image (87).png>)

It is frequently helpful to use this feature to create sections of geometry from multiple elements which may then be connected using the _Join Vectors_ command as discussed below.

If all possible intersections are interacted with, the dialog:

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

will pop up, OK, OK, will then return to the main Design tab.

#### Geometric Interactions

With Boolean Operations and the Trim Vector or Region Builder tools a number of possible interactions are possible. Given a set of curves, for example a rectangle with a circle superimposed:

![](<.gitbook/assets/image (86).png>)

Boolean Union results in:

![](<.gitbook/assets/image (145).png>)

Boolean Intersection:

![](<.gitbook/assets/image (105).png>)

and there are two possibilities for Boolean Subtraction depending on the key object:

Circle as key object:

![](<.gitbook/assets/image (316).png>)

Rectangle as key object:

![](<.gitbook/assets/image (311).png>)

while the Trim Vectors command allows one to trim the various vectors which overlap:

![](<.gitbook/assets/image (239).png>)

![](<.gitbook/assets/image (321).png>)

allowing one to make asymmetrical designs which are not easily done with Boolean operations, and which would require additional geometry (or editing the geometry to be used beforehand):

![](<.gitbook/assets/image (78).png>)

A further consideration is that the Trim Vectors command results in Curve objects which may be joined, and which will not result in polylines for objects which have Curves:

![](<.gitbook/assets/image (263).png>)

#### Region Builder

A new feature in Build 847 is Region Builder:

<figure><img src=".gitbook/assets/image (392).png" alt=""><figcaption></figcaption></figure>

which afford an interactive approach to working with overlapping and intersecting geometry:

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption></figcaption></figure>

clicking on a region will turn it green:

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption></figcaption></figure>

adding it to what will be output at the end of the command (clicking on a green region will toggle it to red and remove it from the output):

<figure><img src=".gitbook/assets/image (395).png" alt=""><figcaption></figcaption></figure>

Once the desired selection is achieved:

<figure><img src=".gitbook/assets/image (396).png" alt=""><figcaption></figcaption></figure>

"Done"

<figure><img src=".gitbook/assets/image (397).png" alt=""><figcaption></figcaption></figure>

will return the desired region as an outline (possibly with nested interior regions).

#### Drawing Tutorials

A very basic drawing task is to draw an oval. Originally this tutorial was available at: [http://community.carbide3d.com/t/lets-draw-an-ellipse-with-new-users/4194](http://community.carbide3d.com/t/lets-draw-an-ellipse-with-new-users/4194) — and is provided here in an updated form.

Start by launching Carbide Create — in Job Setup (gear icon) set the width of the drawing area to 20″, the height to 15″, and go into Job Setup | Document background | Edit Ensure the grid spacing is 0.50″. Download the following file:

![](.gitbook/assets/Cc_diamond.png)

Placing it on the background layer scaled so that it fills the entire drawing area (scaling to 0.557 should work) and lines up with the grid. Ensure that Snap to Grid is enabled.

Select the **Curve** tool and click on each of the four points of the placed image, clicking again on the first to close the path.

Download and place the image below on the background scaled as before:

![](.gitbook/assets/Cc_ellipse.png)

Select the path and go into **Node Edit** Mode and right-click on each node and select "Toggle Smooth" (or press the _s_ key) and drag the off-curve nodes to match the positioning of the background image.

The following additional drawing tutorials are available:

* [https://community.carbide3d.com/t/lets-make-a-b-for-anyone/14223](https://community.carbide3d.com/t/lets-make-a-b-for-anyone/14223) — drawing more complex forms with the Curve tool
* [https://community.carbide3d.com/t/how-to-draw-a-compass-rose/16170](https://community.carbide3d.com/t/how-to-draw-a-compass-rose/16170) — using rotation
* [https://community.carbide3d.com/t/how-to-draw-a-star-carbide-create/16022](https://community.carbide3d.com/t/how-to-draw-a-star-carbide-create/16022)
* [https://community.carbide3d.com/t/six-ways-to-round-a-corner/53827](https://community.carbide3d.com/t/six-ways-to-round-a-corner/53827)

and if one has difficulty drawing up anything, either post on the Carbide 3D community forums: [https://community.carbide3d.com/](https://community.carbide3d.com/) or e-mail in to [support@carbide3d.com](mailto:support@carbide3d.com) and we will do our best to assist.

There is also the game:

{% embed url="https://bezier.method.ac" %}

which is a useful tutorial and exercise, though to facilitate gameplay, it shows many incorrect constructions.

### Quadratic B-Splines

A curve which alternates on-curve and off-curve nodes, B-Splines are used for TrueType fonts, since their calculation is efficiently done, but are not used in typical CAD or Bézier curve drawing applications because of the difficulty in editing them. Note that when TrueType fonts are converted to paths, conversion from B-Splines to Bézier curves may result in odd node placement.

## Arrangement

There are of course several possible arrangements for multiple pieces of geometry:

* Adjacent/coincident/superimposed — the geometries are actually touching along some edges
* Overlapping/intersecting — the geometries overlap or intersect
* Nesting — each piece of geometry either contains, or is contained by the other piece(s) of geometry
* No interaction — geometries do not interact in any fashion

Best practice is for geometries to either nest or have no interaction — the other two possibilities have potential interactions and implications which will be discussed in [Toolpaths](toolpaths.md). Best practice when it is necessary to have such geometry is to use Layers to separate them.

## Other Features

CAD and drawing programs may have a number of other features, depending on their intended use. Some of these include:

### Job Setup (gear icon)

This allows setting:

* Stock size: Width (X), Height (Y) — note that the minimum dimension is 25mm, maximum 200 inches
* Model Resolution (for the 3D model in Pro mode)
* Stock Thickness (Z)
* Zero Height: Top or Bottom
* Toolpath Zero: Lower-Left, Center-Left, Top-Left, Center
* Material and Machine — these are legacy settings and have no effect
* Retract height — also termed Safety height, this is how much the machine will lift in-between toolpaths
* Units: Inch or millimeters

<figure><img src=".gitbook/assets/image (426).png" alt=""><figcaption></figcaption></figure>

### Set Grid

This allows setting the spacing of the grid, or by checking or unchecking a checkbox, showing or hiding it.

<figure><img src=".gitbook/assets/image (427).png" alt=""><figcaption></figcaption></figure>

Note that the drawing of the grid will dynamically re-size depending on zoom level.&#x20;

### Set Background

It is possible to load a background image as noted above and use it as a reference. For further specifics see: [https://community.carbide3d.com/t/importing-a-file-or-a-backgound-image/27166](https://community.carbide3d.com/t/importing-a-file-or-a-backgound-image/27166)

### Group Vectors/Ungroup Vectors

When two or more objects are selected, the command **Group Vectors** becomes available:

![](<.gitbook/assets/image (205).png>)

which will then group the current selection so that it may be selected and manipulated as a unit.

This may be undone using the command **Ungroup Vectors**:

![](<.gitbook/assets/image (177).png>)

### Layers

Carbide Create supports layers since version 521. Available under Edit | Show Layers in versions prior to build 814:

![](<.gitbook/assets/image (92).png>)

(or using the alphabetic keyboard shortcut _l_)

it then affords the ability to create and name layers (or delete them), as well as to color-code them (by clicking on the color swatch in current versions):

![](<.gitbook/assets/image (310).png>)

and to move objects to specific layers and to hide/show, or lock/unlock layers, or set a layer to be "Active" (which will cause all new objects to be created on that layer).

<figure><img src=".gitbook/assets/image (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

Since Build 814, the layer functionality has moved to a persistent pane beneath the tool area:

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption></figcaption></figure>

and all layer functionality is accessible from the icons associated with each layer, including functionality for the palette as a whole (so to make a new layer, click on the gear icon button for _any_ layer, or click the + buttun under the Layer palette), as well as functionality specific to the layer associated with the gear icon button:

* Activate
* Select all on Layer
* Move Selection to Layer
* Rename
* Hide/Show
* Lock
* Delete
* Move Up
* Move Down

The color swatch for a given layer may be clicked on to bring up a dialog to change the color used for that layer. It is also possible to toggle the icons for show/hide and lock/unlock by double-clicking on them.

A Layer is an organizational tool which allows one to separate geometry and colour-code it​ and may exist in one of several states:

* **ACTIVE** (indicated by being bold, must also be unlocked and visible/not-hidden) — all new objects will be created on the ACTIVE layer. Double-clicking on a layer will set it to be the **ACTIVE** layer.
* Hidden (indicated by strike-through)
* Locked (indicated by closed padlock)
* not ACTIVE — (all layers other than the active layer) elements may be selected/manipulated, but adding elements to a layer is done by using the menu to move the current selection to the desired layer

​How they are used, depends on a given project and how a user wishes to approach it:

* a two-sided job might have separate layers for each side ​
* a file with multiple parts might have each part on a separate layer
* a file with multiple tools or which has different types of toolpaths or toolpaths which cut to different depths might have the geometry for each tool/toolpath type/depth on a separate layer, and use the Toolpath facility to associate a toolpath with a layer ​
* a file which is created from an auto-tracing might have the initial version duplicated and moved to a separate locked layer for reference

or, any other usage which assists in working with geometry and other elements in the application.

Build 839 updated the DXF import parser to allow an option for preserving layers from a DXF:

<figure><img src=".gitbook/assets/image (406).png" alt=""><figcaption></figcaption></figure>

### Duplication and Arrays

A useful feature in many drawing or CAD programs is the ability to duplicate or create arrays of objects. Carbide Create affords four options for this:

* Copy/Paste ― a selection may be copied into memory and then pasted, either centered on the current cursor location, or if the cursor is not within the drawing area, stacked on top of the original
* Duplicate ― Edit | Duplicate Selected (ctrl or command d), this allows placing duplicates by clicking and affords a series of checkboxes which allow one to Keep Groups, Keep Toolpath Links, and/or Duplicate to Current Layer
* Linear Array ― allows rectangular arrangements
* Circular Array ― allows polar arrangements

To create an array, select one or more objects, invoke the desired command, and then specify the parameters for the array.

#### Linear Arrays

<figure><img src=".gitbook/assets/image (379).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (380).png" alt=""><figcaption></figcaption></figure>

#### Circular Arrays

<figure><img src=".gitbook/assets/image (381).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (382).png" alt=""><figcaption></figcaption></figure>

Circular Arrays afford a number of options and are well-suited to creating geometry which requires symmetry. For example, a five-pointed star may be easily drawn by rotating a triangle to have 5 instances (one original, the selected orange dashed key object, and four copies indicated by blue proxies):

![](<.gitbook/assets/image (234).png>)

and then drawing multiple overlapping polylines using the tips of the rotated triangles which defines the star shape:

![](<.gitbook/assets/image (117).png>)

and Boolean unioning them:

![](<.gitbook/assets/image (306).png>)

### File Notes

Carbide Create 7 added the feature of adding notes to a file:

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption></figcaption></figure>

Such notes may have the option of always showing when the file is opened as a reminder:

![](<.gitbook/assets/image (2) (1) (1).png>)

### Tabs

Carbide Create 7 moves Tabs to the Design pane:

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption></figcaption></figure>

which may then be instantiated in the Toolpath pane using Contour or Cutout toolpaths (and their settings adjusted), or ignored by unchecking the appropriate checkbox.

## Geometry

When drawing and modeling it is often necessary to place parts relative to the original positioning based on a distance and possibly rotation determined by the dimensions of the parts. Geometry and trigonometry allow the calculation of such positioning, usually in terms of right triangles, or chords for elements based on circles or segments of circles.

Note that to assist with this, or to render the need for calculation moot, there is a Measurement tool as noted above. Often, simply drawing out a design in full will resolve all dimensions and angles:

* [https://community.carbide3d.com/t/oar-holder-project/89832](https://community.carbide3d.com/t/oar-holder-project/89832)
* [https://community.carbide3d.com/t/designing-a-closet-shoe-rack-with-manual-tiling/89871](https://community.carbide3d.com/t/designing-a-closet-shoe-rack-with-manual-tiling/89871)

There are of course several different sorts of triangles depending on the specifics of their angles and the length of their sides.

By length:

* scalene ― all sides are different lengths
* isosceles ― two sides are the same length
* equilateral ― all three sides are the same length

By angles:

* right triangle ― one angle is 90 degrees (may also be an isosceles or scalene triangle)
* oblique ― no angle is equal to 90 degrees
* obtuse ― one angle is greater than 90 degrees
* acute ― all angles are less than 90 degrees

Depending on the angles and the orientation of a given triangle, various labeling may be appropriate.

For specific triangles, different formulae apply.

We begin of course with the Pythagorean theorem:

$$
a^2 + b^2 = c^2
$$

which allows us to determine the length of one side of a right triangle, given the lengths of the other two sides.

$$
c = \sqrt{a^2 + b^2}
$$

$$
b = \sqrt{c^2 - a^2}
$$

$$
a = \sqrt{c^2 - b^2}
$$

All the possible formulae for calculating the lengths of the sides of a right triangle are:

![Formulae for calculating lengths of triangle sides.](.gitbook/assets/triangle-sides.png)

Similarly, the angles of a right triangle may be calculated by:

<figure><img src=".gitbook/assets/triangle-angles (1).png" alt=""><figcaption><p>Formulae for calculating the angles of a right triangle.</p></figcaption></figure>

Projects involving circles are usually calculated in terms of chords, radius, and the height of the chord segment.

![Formulae for calculating radius, length or chord, and height of chord segment.](.gitbook/assets/circle-chord.png)

Websites for this sort of thing:

* [https://www.mathportal.org/calculators/plane-geometry-calculators/right-triangle-calculator.php](https://www.mathportal.org/calculators/plane-geometry-calculators/right-triangle-calculator.php)
* [https://www.wermac.org/others/convert\_right\_triangle\_calculation.html](https://www.wermac.org/others/convert_right_triangle_calculation.html)
* [http://ambrnet.com/TrigoCalc/Circle3D.htm](http://ambrnet.com/TrigoCalc/Circle3D.htm)
* [https://mathopenref.com/arcradius.html](https://mathopenref.com/arcradius.html)
* [https://www.omnicalculator.com/construction/taper](https://www.omnicalculator.com/construction/taper)

## Additional Features

Beyond just drawing, vector drawing and CAD/CAM programs may have many additional features which go beyond just manipulating geometry or other elements. Many are adjuncts to Toolpaths but are mentioned here since there is often an element of geometrical editing which they address. They are divided between bundled and being only available in the Pro version. A few which Carbide Create has include (it is possible that additional feature(s) may be in betas which are still in testing):

* Check Cutter Access — interactively demonstrates if a specified diameter of tool will fit within the current selection (note that this is also available when Node Editing as noted above)
* Image Tracing — rather than manually re-draw a pixel image: [https://community.carbide3d.com/t/carbide-create-re-drawing/15811](https://community.carbide3d.com/t/carbide-create-re-drawing/15811) it is possible to import a pixel image and auto-trace it: [https://community.carbide3d.com/t/carbide-create-image-tracing/31208](https://community.carbide3d.com/t/carbide-create-image-tracing/31208) (note that tracing is inherently black and white, on/off, and that it may be necessary to adjust the Threshold setting and trace multiple times in order to capture all details of an image, see: [https://community.carbide3d.com/t/how-to-use-multiple-image-traces-to-capture-all-details-in-an-image/65714](https://community.carbide3d.com/t/how-to-use-multiple-image-traces-to-capture-all-details-in-an-image/65714)). A further consideration is that at this time, only outline tracing is offered, so a line drawing will result in doubled-up (inside and outside) geometry — deleting one and offsetting a suitable distance is an expedient way to address this.

<figure><img src=".gitbook/assets/image (162).png" alt=""><figcaption></figcaption></figure>

* Inlay — originally made available at [https://community.carbide3d.com/t/inlay-mode-for-carbide-create/59115](https://community.carbide3d.com/t/inlay-mode-for-carbide-create/59115) since then, a new inlay mode has become standard: [https://community.carbide3d.com/t/inlay-update-in-carbide-create/78451](https://community.carbide3d.com/t/inlay-update-in-carbide-create/78451)
* Post Processor — this is a concept specific to CAM tools. G-code is available in many dialects, so an application will use a post-processor to adapt the specifics of the G-code to match the dialect used by the firmware in a specific machine. Carbide Create affords four post-processors: Basic G-code — this should be simple enough to work in pretty much any machine, Grbl — this is the firmware used by Carbide 3D machines (and many others) and should work in any machine which uses that G-code interpreter (note that Grbl uses LinuxCNC as a reference implementation, which in turn uses Mach 3, which is a de facto industry standard, so this should work for a wide variety of machines), and Carbide 3D Nomad/Shapeoko — these post-processors support Carbide 3D machines, and all of the possible accessories, including the BitRunner or VFD spindle (affording tool on/off and possibly speed control), or the BitSetter (which allows for measurement of tool length offset and tool changes). Note that there is an option for programming custom post-processors: [https://carbide3d.com/hub/faq/create-pro-custom-post-processor/](https://carbide3d.com/hub/faq/create-pro-custom-post-processor/)
* 3D file format (e.g., STL or OBJ) Import — this is a feature in Pro, which allows importing an STL centered on the geometry which is selected when it is imported: [https://community.carbide3d.com/t/instructions-on-how-to-3d-carve-using-cc-v7-pro/48906/12](https://community.carbide3d.com/t/instructions-on-how-to-3d-carve-using-cc-v7-pro/48906/12)
* Create Outline Vectors — in Carbide Create Pro, it is possible to right-click a 3D component in the 3D Model view so as to trace it at a specified vertical elevation. This affords using such outlines (or offsets from them) to delimit toolpaths in relation to 3D structures.
* Tiling — another Pro feature: [https://community.carbide3d.com/t/toolpath-tiling-in-carbide-create-pro/59334](https://community.carbide3d.com/t/toolpath-tiling-in-carbide-create-pro/59334) this may be done manually as noted at: [https://community.carbide3d.com/t/tiling-questions-issues/14352/5](https://community.carbide3d.com/t/tiling-questions-issues/14352/5)
* Toolpath Volume — another Pro feature, this allows one to know in advance how much epoxy will be needed to fill a given toolpath: [https://community.carbide3d.com/t/carbide-create-beta-760/68493/23](https://community.carbide3d.com/t/carbide-create-beta-760/68493/23)
* Nesting — another Pro feature, this automates arranging multiple objects as efficiently as possible, using the minimum area of stock material

## Resources

For further information on Carbide Create please see:

* [https://carbide3d.com/files/pdf/carbide-create-v5.pdf](https://carbide3d.com/files/pdf/carbide-create-v5.pdf) (the official manual for v5)
* [https://carbide3d.com/hub/courses/create/](https://carbide3d.com/hub/courses/create/) (a collection of tutorial videos on the 2D aspects)
* [https://carbide3d.com/hub/courses/create-pro/](https://carbide3d.com/hub/courses/create-pro/) (a collection of videos on the features added by the Pro licensing mode)
* [http://community.carbide3d.com/c/software/carbide-create](http://community.carbide3d.com/c/software/carbide-create) (a community forum)
* [https://community.carbide3d.com/c/tutorials/14](https://community.carbide3d.com/c/tutorials/14) (a list of tutorials, mostly for Carbide Create)
* [https://carbide3d.com/carbidecreate/shortcuts](https://carbide3d.com/carbidecreate/shortcuts)

![](.gitbook/assets/Carbide3D_create_motion_keyboard_shortcuts.png)

* [https://community.carbide3d.com/t/keyboard-cheat-sheet-for-carbide-create-and-motion/7839](https://community.carbide3d.com/t/keyboard-cheat-sheet-for-carbide-create-and-motion/7839)
* [https://old.reddit.com/r/shapeoko/wiki/carbidecreate](https://old.reddit.com/r/shapeoko/wiki/carbidecreate) (a wiki page)

Carbide Create has been the subject of a number of Carbide 3D blog posts which together with various posts about beta versions on the Carbide 3D Community Forums capture the history of its development:

* [https://carbide3d.com/blog/carbide-create-876/](https://carbide3d.com/blog/carbide-create-876/)
* [https://carbide3d.com/blog/carbide-create-node-editing/](https://carbide3d.com/blog/carbide-create-node-editing/)
* [https://carbide3d.com/blog/create-v8/](https://carbide3d.com/blog/create-v8/)
* [https://carbide3d.com/blog/create-big-file-update/](https://carbide3d.com/blog/create-big-file-update/)
* [https://carbide3d.com/blog/carbide-create-v7/](https://carbide3d.com/blog/carbide-create-v7/)
* [https://carbide3d.com/blog/carbide-create-v6-done/](https://carbide3d.com/blog/carbide-create-v6-done/)
* [https://carbide3d.com/blog/carbide-create-v6-is-almost-ready/](https://carbide3d.com/blog/carbide-create-v6-is-almost-ready/)
* [https://carbide3d.com/blog/merging-script-fonts-in-carbide-create/](https://carbide3d.com/blog/merging-script-fonts-in-carbide-create/)
* [https://carbide3d.com/blog/carbide-create-v6/](https://carbide3d.com/blog/carbide-create-v6/)
* [https://carbide3d.com/blog/carbide-create-527/](https://carbide3d.com/blog/carbide-create-527/)
* [https://carbide3d.com/blog/layers-in-carbide-create/](https://carbide3d.com/blog/layers-in-carbide-create/)
* [https://carbide3d.com/blog/carbide-create-413-released/](https://carbide3d.com/blog/carbide-create-413-released/)
* [https://carbide3d.com/blog/carbide-create-400/](https://carbide3d.com/blog/carbide-create-400/)
* [https://carbide3d.com/blog/carbide-create-316/](https://carbide3d.com/blog/carbide-create-316/)
* [https://carbide3d.com/blog/carbide-create-315/](https://carbide3d.com/blog/carbide-create-315/)
* [https://carbide3d.com/blog/carbide-create-311/](https://carbide3d.com/blog/carbide-create-311/)
* [https://carbide3d.com/blog/carbide-create-310/](https://carbide3d.com/blog/carbide-create-310/)
* [https://carbide3d.com/blog/carbide-create-308/](https://carbide3d.com/blog/carbide-create-308/)
* [https://carbide3d.com/blog/carbide-create-307/](https://carbide3d.com/blog/carbide-create-307/)
* [https://carbide3d.com/blog/carbide-create-306/](https://carbide3d.com/blog/carbide-create-306/)
* [https://carbide3d.com/blog/carbide-create-305/](https://carbide3d.com/blog/carbide-create-305/)
* [https://carbide3d.com/blog/carbide-create-304/](https://carbide3d.com/blog/carbide-create-304/)
* [https://carbide3d.com/blog/carbide-create-303/](https://carbide3d.com/blog/carbide-create-303/)
* [https://carbide3d.com/blog/carbide-create-302/](https://carbide3d.com/blog/carbide-create-302/)
* [https://carbide3d.com/blog/carbide-create-301/](https://carbide3d.com/blog/carbide-create-301/)
* [https://carbide3d.com/blog/carbide-create-290/](https://carbide3d.com/blog/carbide-create-290/)
* [https://carbide3d.com/blog/carbide-create-build-289/](https://carbide3d.com/blog/carbide-create-build-289/)
* [https://carbide3d.com/blog/carbide-create-289/](https://carbide3d.com/blog/carbide-create-289/)
* [https://carbide3d.com/blog/big-carbide-create-update/](https://carbide3d.com/blog/big-carbide-create-update/)
* [https://carbide3d.com/blog/Carbide-Create-Now-With-V-Carving/](https://carbide3d.com/blog/Carbide-Create-Now-With-V-Carving/)

## Third Dimensional Shapes

Extending all of these into 3 dimensions becomes more complex with each additional element, each of which complicates the mathematics.

The Toolpaths pane of Carbide Create affords a number of options to realize 2D geometry as 3D elements cut away from the stock: [https://willadams.gitbook.io/design-into-3d/toolpaths](https://willadams.gitbook.io/design-into-3d/toolpaths) and the Pro mode adds even more: [https://willadams.gitbook.io/design-into-3d/3d-modeling-from-2d-geometry](https://willadams.gitbook.io/design-into-3d/3d-modeling-from-2d-geometry)

Up through arcs and regular curves, these are usually manageable, as is expressed in constructive solid geometry (CSG), and OpenSCAD (and its Blockly derivative BlockSCAD, or fork (Open)PythonSCAD [https://pythonscad.org/](https://pythonscad.org/)) is essentially a scripting front-end for this. Extending arbitrary curves into 3-dimensional space involves complex geometric calculations which are the domain of 3-dimensional modeling tools such as Blender or Dune 3D or FreeCAD and various commercial programs such as Alibre [https://www.alibre.com/](https://www.alibre.com/) or Moment of Inspiration 3D [https://moi3d.com/](https://moi3d.com/). Fortunately, the regular polygons and extruded shapes of CSG afford one a very wide array of design options.
