# Cellular Jitter & Range Analyzer (FastNoise Lite implementation)

A single-file, client-side interactive visualizer designed to inspect and analyze the mathematical behavior, boundary constraints, and output value ranges of the cellular (Voronoi/Worley) noise implementation in [FastNoise Lite](https://github.com/Auburn/FastNoiseLite) (euclidean distance), showing how jitter modifications affect the actual output value range.

## Overview

In the FastNoise Lite implementation, a constant subtraction of `-1.0` is applied to multiple distance metrics (e.g., $d_0 - 1.0$), shifting standard Euclidean outputs into predominantly negative or mixed spectrums. Furthermore, the maximum possible distance dynamically alters based on the **Jitter Amplitude**. This tool evaluates these mathematical boundaries in real time through an interactive canvas.

## Features

* **Interactive Cell Inspector:** Hover over the live preview canvas to map exact pixel coordinates back to the underlying grid unit, visualizing individual distances to the closest seed point ($d_0$) and second-closest seed point ($d_1$).
* **7 Cellular Output Types Evaluated:**
  * **CellValue:** Hash value based on cell identity ($[-1.0, 1.0]$ spectrum).
  * **Distance:** $d_0 - 1.0$
  * **Distance2:** $d_1 - 1.0$
  * **Distance2Add:** $\frac{d_0 + d_1}{2} - 1.0$
  * **Distance2Sub:** $(d_1 - d_0) - 1.0$
  * **Distance2Mul:** $(d_0 \times d_1) - 1.0$
  * **Distance2Div:** $(d_0 / d_1) - 1.0$
* **Live Range Bound Diagnostics:** Automatically calculates theoretical minimum and maximum bounds based on your active parameter inputs, identifying whether the active configuration yields a strictly negative, strictly positive, or mixed value spectrum.
* **Jitter Amplitude Simulator:** Adjusts seed point displacement from grid centers across a spectrum of `[-2.00, 2.00]`. Shows exactly how values exceed traditional bounds when gaps between points expand beyond a single grid unit.
* **Pre-computed Structural Comparisons:** Bottom charts provide observed value distribution boundaries across three standardized jitter controls ($0.00$, $0.25$, and $0.50$).

## Technical implementation

* **Grid Context:** Procedural generation occurs over standard $1.0 \times 1.0$ unit squares.
* **Neighborhood Evaluation:** Employs a robust 3x3 neighborhood search algorithm to guarantee distance continuity at cell edges.
* **Distance Metric:** Standard Euclidean distance calculation $\sqrt{\Delta x^2 + \Delta y^2}$.
* **Zero Dependencies:** Formatted using pure HTML5, CSS3, and modern client-side vanilla JavaScript. Render downscaling options are available to provide smoother frame-rate on lower-end devices, as the square root calculations can be heavy on performance.
