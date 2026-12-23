# Axiom Canvas

An offline Android workspace for geometric construction, graphing, and data analysis. A board keeps the drawing, graphs, and data table together so you can compare a construction with an equation or a fitted curve.

## From a drawing to a measurement

- **Construct** points, segments, circles, and polygons. Keep a midpoint centered or two lines perpendicular as you edit the figure.
- **Measure** lengths, angles, areas, and perimeters with calibrated units and adjustable precision.
- **Graph** Cartesian, polar, parametric, implicit, and piecewise functions. Change parameters and trace the result on the canvas.
- **Analyze** a CSV or enter measurements in a table. Add computed columns, fit a linear, quadratic, or exponential model, and send the points and fitted curve to the board.

Save a board as a project to edit later, export the drawing as PNG, SVG, or PDF, or export table data as CSV.

## Source and version

[Browse the source](source/) · [Download the source ZIP](axiom-canvas-source.zip) · [Check the SHA-256 digest](SHA256SUMS.txt) · [Read the measurement and parser code](CODE_EXAMPLES.md)

The [expression parser](source/app/src/main/java/io/axiom/canvas/ExpressionParser.java), [measurement logic](source/app/src/main/java/io/axiom/canvas/Measurements.java), and [data table](source/app/src/main/java/io/axiom/canvas/DataTableModel.java) are written in Java.

The 28-file archive identifies the app as **3.1.0** (version code 5) in both `app/build.gradle` and `BUILD-METADATA.txt`. The original repository description labels the checkpoint v4. A v4 build could not be verified from this archive.

## Build a debug APK

Use JDK 17 and Android SDK platform 35. The project targets Android 14 and supports Android 8.0 or newer. Use the [source directory](source/) or the extracted `axiom-canvas/` folder.

```sh
sh gradlew assembleDebug
```

The archive includes parser and measurement smoke tests in [tools](source/tools/). Its build metadata records earlier checks. No new Android build or device test was performed for this documentation update.
