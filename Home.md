# Overview

This repo is generally divided into 3 separate steps:

1. (VTK Slicing) A 2D slice is extracted from a 3D VTK model and saved as an image.
2. (Pseudo Images) Rotation, cropping, masking, and other operations are applied to the image to convert it to the desired form.
3. (Saving) The images are saved.

The following describes the options used to control the flow as well as each step in more detail.

Note that currently this repo has only been tested on Linux (Ubuntu 18.04)

# Options

Although options were kept as simple as possible, the variety of extraction methods available inevitably requires a complex control set. All options are contained in [export_config.py](https://github.com/adgilbert/pseudo-image-extraction/blob/main/export_config.py) and are organized on several levels.

At the top level is an argparse ArgumentParser. Run ```python create_seg_datset.py -h``` to get a full overview of these options. Some options control which of the 3 steps should be run, others control extraction parameters such as the view or number of images, and others control debugging options.

There are also specific options for each view. Generally these options control the necessary transformations to be applied in step 2. These are defined within export_config.py since these should not generally change between runs. As new views are added new options will be needed here.

Finally there are several dataset specific parameters which can be modified to change the script for new dataset types. These include things such as the ratio of full chamber to LV focused images for apical 4 chamber/2 chamber views.


# VTK Slicing

The first step in the pipeline is to pull slices out from the VTK based models. This action is handled by the [VTKSlicer](https://github.com/adgilbert/pseudo-image-extraction/blob/main/data_handlers/vtk_slicer.py) class. This class is controlled by the options class discussed above. The input is a directory (`--vtk_data_dir`) from which all .vtk files will be collected (up to `--max_models`). 

The class relies on two functions which are determined based on the `--view_name` option. The first is a [landmark finder](https://github.com/adgilbert/pseudo-image-extraction/blob/main/mesh_utils/vtk_landmarks.py). This class finds 3 landmark points which are used to define the plane that will be extracted. For instance for an apical four chamber image it finds the mitral and tricuspid valves and the apex. The second is an [iterator function](https://github.com/adgilbert/pseudo-image-extraction/blob/main/mesh_utils/vtk_iterators.py). Typically several different slices are extracted from the same model to extend the dataset. This class defines how the original base plane can be modified to extract new planes. This consists of defining axes of rotation. The ranges of rotation are controlled by flags in the main argument parser (`--x_axis_rotation_param` and `--y_axis_rotation_param`). Note that the parameter `--rotation_type` can also be used to either extract iterations from a minimum to maximum angle (`--rotation_type "iterate"`) or random rotations with a given standard deviation (`--rotation_type "random"`)

To view how the extracted slices are oriented compared to each other, set the flags `--save_vtk_slices` and `--disable_align_vtk_slices`. This will save a .vtk file for each 2D slice which can then be opened in ParaView with the correct orientation. These options should **not** be set for final extraction since not aligning the slices will cause the export to .png images to fail. 

A [VTKSliceDataframe](https://github.com/adgilbert/pseudo-image-extraction/blob/main/data_handlers/dataframes.py) should be initialized to keep track of the exported slices and this dataframe is then passed into the `create_slices` function of the `VTKSlicer`. This function will automatically save the dataframe using the export options set in the argparse object. Specifically it will be saved to "(`--output_dir`)/(`--name`)/vtk_df_X") where X is the dataframe number. When extracting many slices the size of the dataframe can become large so the VTKSliceDataframe will automatically save and increment X after a certain number of rows are reached. The dataframe will save both an Excel (.xlsx) and pickle (.pck) version of each dataframe. The excel version contains the parameters for easy viewing while the pickle version contains the actual image data. 

The actual slicing logic is contained in the `VTKSlicer._create_slice` function. 



