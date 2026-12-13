<h1 align="center">Mevislab - Medical Image Processing Workbench on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Mevislab - medical imaging, DICOM import, visual programming, image visualization</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mevislab on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://hendrawalker.github.io/mevislab/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Mevislab
​
Mevislab is a medical image processing and visualization framework developed by MeVis Medical Solutions AG and Fraunhofer MEVIS. It combines a visual network editor for rapid prototyping with scripting, DICOM import, and 2D/3D rendering on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core or higher |
| RAM | 8 GB | 32 GB or more |
| GPU | OpenGL 3.3 capable | Dedicated GPU with 4 GB VRAM |
| Storage | 5 GB free space | 20 GB SSD free space |
| Display | 1280x1024 | 1920x1080 or higher |

## Recipes

### Recipe 1: Load a DICOM series into the network

Bring a patient study into a Mevislab network for inspection.

1. Add a `LocalImage` module to the network area.
2. In the module panel, click `Filename` and browse to the folder containing the DICOM files.
3. Confirm the series selection dialog and press `Apply`.
4. Connect its output to a `View2D` module to view slices.
​
**Gotcha:** DICOM folders with mixed series may prompt a series chooser; pick exactly one series per `LocalImage` module.

### Recipe 2: Build a smoothing pipeline with a Gaussian filter

Reduce noise before further processing on a loaded image.

1. Add a `GaussianFilter` module from the module library.
2. Connect the image output to the `GaussianFilter` input.
3. Set `StandardDeviation` in the module panel and press `Apply`.
4. Connect the filter output to `View2D` and compare against the original.

**Gotcha:** Large standard deviation values on 3D volumes can raise memory use and processing time sharply.

### Recipe 3: Register two volumes with the registration wizard

Align a moving image onto a fixed reference image.

1. Add `ImageRegistration` modules to the network, or open `File > New` and choose a registration example.
2. Provide the fixed and moving image via `LocalImage` modules.
3. Set the transformation model and metric in the panel, then run the optimizer.
4. Inspect the result in `View2D` with linked slice views.

**Gotcha:** Ensure both volumes have comparable voxel spacing; mismatched spacing skews the optimizer.

### Recipe 4: Export a surface mesh to STL

Export a segmented surface for external 3D printing or CAD tools.

1. Load the label image and add a `WEMFromLabelImage` module.
2. Connect the label volume and set the label value to extract.
3. Add `WEMSmooth` and connect it to the generated surface.
4. Add `WEMModule` or an STL exporter and write the file.

**Gotcha:** Unsmoothed marching cubes output can produce very large STL files; always decimate or smooth first.

### Recipe 5: Create a simple custom module with the Module Wizard

Package part of the network into a reusable module.
​
1. Select the modules you want to wrap in the network area.
2. Open `Extras > Module Wizard` and choose to create a macro module.
3. Define the visible input, output, and parameter fields.
4. Save the module and reload the module library.

**Gotcha:** Newly created modules must be saved into a path inside the module search path, or they will not appear.

### Recipe 6: Debug a network with the Macro and Module Inspector

Find why values are missing or a module shows errors.

1. Reopen the network and check modules flagged with a warning icon.
2. Open the module panel and verify input connections are present.
3. Use `Extras > Module Inspector` or the network inspector to read the module state.
4. Fix connections or parameters, then re-run `Apply`.

**Gotcha:** Some modules do not process until the network is validated; use `Reload` to force a re-evaluation.

## FAQ

### Can Mevislab run Python scripts alongside visual networks?

Yes. The Python scripting interface can be used alongside the network editor, and modules such as `PythonImage` bridge scripts into the data flow.

### Does Mevislab support custom C++ modules?

Yes. A module SDK lets developers write C++ modules that integrate with the network and the MeVisLab runtime.

### Which file formats can Mevislab import?

DICOM, NIfTI, NRRD, MetaImage, and several common raster formats are supported through loader modules.

### Can results be viewed in 3D from within Mevislab?

Yes. Modules like `View3D` render volume, surface, and slice views from within the same network.

## Notes

MevisLab is a product of MeVis Medical Solutions AG and Fraunhofer MEVIS. Windows is a trademark of Microsoft Corporation. All other product and company names are trademarks or registered trademarks of their respective holders.

<!-- m:1580bfa23f -->
