# How to run ?

## Step 1: Installling dependencies

Make sure dependencies in file `setup.py` are installed

If not, run : `python setup.py`

## Step 2: Setup data folder

To augment the data you must have the data folder properly setup. This means that the processed folder was generated :
processed
|
|- - - vid_name
|         |
|         | - - - Xfps
|         |        |
|         |        | - - - yolov7.json

## Step 3: import the library 
To run the function you need to import the following :
`from tactus_data.utils.data_augment import gridParam, Path
from tactus_data.datasets.dataset import augment_all_vid`

## Step 4: Create Grid

Initialize the grid you will use to augment data. You can create your own grid by calling the grid param class or using the init_test function of grid param for default augment values.

`grid = gridParam
grid.init_test(grid)`

## Step 5: Run the augment_all_vid() function

You can now run the function using appropriate parameter

augment_all_vid(input_folder_path,grid,fps)





