# KAMM - Klipper Automated Mop Macro

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Klipper](https://img.shields.io/badge/Klipper-Macro-blue)

**KAMM** is a smart, geometry-based nozzle scrubbing macro for Klipper printers.

Unlike traditional macros that require manual definition of brush width, height, and orientation, KAMM uses a **Bounding Box** logic. You simply define the entry point (Start) and the opposing corner (End), and KAMM handles the math.

## ✨ Features

* **Auto-Orientation:** Automatically detects if your brush is mounted horizontally or vertically based on your coordinates.
* **Bounding Box Logic:** No need to measure brush sizes. Just define two diagonal corners.
* **Smart Pattern Generation:** Calculates the perfect zigzag path based on your defined `step` (density) and `angle`.
* **Reverse & Repeat:** Supports multiple passes with speed ramping (start slow, get faster) and optional "reverse" passes for efficient movement.
* **Safe Z-Hops:** Configurable travel and scrubbing heights to prevent collisions.

## 📥 Installation

1.  Download `kamm.cfg` (or copy the code) into your Klipper configuration directory.
2.  Include the file in your `printer.cfg`:
    ```printer.cfg
    [include kamm.cfg]
    ```
3.  Restart Klipper.

## ⚙️ Configuration

Open `kamm.cfg` and edit the `[gcode_macro _KAMM_Variables]` section.

### Heights & Safety (Critical!)

KAMM uses a Z-logic to prevent crashes and support different brush types.

* **`variable_z_hop` (Relative):** How much to lift the nozzle *relative to its current position* before travelling to the brush.
  * *Example:* If your print ends at Z=100 and `z_hop` is 5, it lifts to 105.

* **`variable_brush_z` (Absolute):**
  * **Set to > 0 (e.g., 3.0):** For **Bed-Mounted Brushes**. The nozzle will descend to this exact height to scrub.
  * **Set to 0:** For **Gantry-Mounted Brushes** (fixed to X-axis) or fixed-height setups. The nozzle will NOT change its absolute Z height at the brush location (it only applies the Z-hop).

### The Bounding Box Concept
You don't need to worry about positive or negative directions.
1.  **Start Point:** Move your nozzle to the corner of the brush where you want the clean to **begin** (usually closest to your purge bucket or the shortes way from your park position).
2.  **End Point:** Move your nozzle to the diagonally opposite corner.

```Examples
       (Vertical Setup)           (Horizontal Setup)
      +-------------+ B          +--------------------------+ A
      | /////////// |            |  //////////////////////  |
      | /////////// |            |  //// BRUSH SURFACE ///  |
      | /////////// |            |  //////////////////////  |
      | // BRUSH // |            +--------------------------+
      | / SURFACE / |           B
      | /////////// |
      | /////////// |
      | /////////// |
      +-------------+
     A

     A = variable_brush_start_x / y
     B = variable_brush_end_x / y
```

## 🚀 Usage

You can add KAMM to your PRINT_START macro or call it manually.

```
[gcode_macro PRINT_START]
gcode:
    # ... heating and homing ...
    CLEAN_NOZZLE     # If you renamed it, or just:
    KAMM
    # ... purging and printing ...
```

### Runtime Parameters

You can override any variable when calling the macro:

```
# Do a quick wipe with only 1 pass
KAMM REPEAT=0

# Do a very dense, slow deep clean
KAMM STEP=0.5 SPEED=100 REPEAT=3
```

### 🤝 Contributing

Contributions are welcome! If you want to add new patterns (circles, spirals) or improve the logic, feel free to fork and submit a Pull Request.

### 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.