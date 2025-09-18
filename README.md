# Dashboard Detection & OCR — README (Short)

## Overview

A compact pipeline to extract analog (speed, RPM) and digital (range, temperature, gear) readings from car dashboard images, and to detect common warning icons. Combines OpenCV (template matching, edge detection, Hough lines) with OCR (EasyOCR / pytesseract) for reliable, fast extraction.

---

## Features

* Icon detection via template matching (check engine, ABS, airbag, etc.)
* Analog needle detection using masked Canny + HoughLines and angle→value mapping
* Digital readout OCR with preprocessing (equalization, adaptive thresholding)
* ROI derivation from template anchors for adaptable layouts
* Tunable parameters for calibration and speed/performance trade-offs

---

