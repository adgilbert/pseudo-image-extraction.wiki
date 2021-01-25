# Overview

This repo is generally divided into 3 separate steps:

1. (VTK Slicing) A 2D slice is extracted from a 3D VTK model and saved as an image.
2. (Pseudo Images) Rotation, cropping, masking, and other operations are applied to the image to convert it to the desired form.
3. (Saving) The images are saved.

The following describes the options used to control the flow as well as each step in more detail.

# Options

Although options were kept as simple as possible, the variety of extraction methods available inevitably requires a complex control set. All options are contained in [export_config.py](https://github.com/adgilbert/pseudo-image-extraction/blob/main/export_config.py) and are organized on several levels.

At the top level is an argparse ArgumentParser. Run `python create_seg_datset.py -h' to get a full overview of these options


# VTK Slicing

The first step in the pipeline is to pull slices out from the VTK based models. This action is handled by the [VTKSlicer](https://github.com/adgilbert/pseudo-image-extraction/blob/main/data_handlers/vtk_slicer.py) class.1. 

