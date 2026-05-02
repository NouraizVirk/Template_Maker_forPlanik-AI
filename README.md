# Planik-AI Zone Editor (Template Maker)

A specialized web-based tool for generating architectural template post-processing code for the **Planik-AI** floorplan generation pipeline.

## Overview
This tool allows architects and developers to manually define zones (Garage, Setbacks, etc.) on top of generated floorplan boundaries. These zones are used to refine the final architectural draft and ensure compliance with local building codes (e.g., Pakistani residential standards).

## Features
- **Boundary Loading**: Load `.pkl` or `.json` boundary data extracted from floorplans.
- **Image Integration**: Upload floorplan images to use as a reference for drawing zones.
- **Smart Snapping**: Edges automatically snap to wall lines and existing zone boundaries for precision.
- **Zone Types**:
  - `Boundary (Plot)`: Define the overall plot area.
  - `Garage`: Designate parking areas.
  - `Front Setback`: Regulatory front space.
  - `Rear Setback`: Regulatory rear space.
  - `Side Setback`: Regulatory side space.
- **Code Generation**: Instantly generate Python code snippets ready to be pasted into `template_postprocess.py`.
- **Interactive Editing**: Resize and move zones directly on the canvas.

## Usage
1. **Load Data**: Load your `boundaries.json` or `.pkl` file.
2. **Upload Image**: Drag and drop the corresponding floorplan PNG.
3. **Select Zone**: Choose a zone type from the sidebar.
4. **Draw**: Click and drag on the canvas to define the zone. Use the "Auto-fit" button for quick boundary alignment.
5. **Generate**: Click **"⚡ generate code"** to get the Python snippet.
6. **Paste**: Copy the generated code into the `_template_for()` function in your `template_postprocess.py` file.

## Technical Details
- Built with Vanilla HTML5 Canvas and Javascript.
- No external dependencies required.
- Supports coordinate matching between pixel-based images and geometric boundary data.

---
*Part of the Planik-AI Architectural Drafting Suite.*
