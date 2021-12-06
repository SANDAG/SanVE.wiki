Once VisionEval and VERSPM are installed, a directory with sample data will be available at `../models/VERSPM/`.

- The VERSPM directory serves the dual purposes of providing sample data and serving as a template for local modification to other regions.
- The `../models/VERSPM/` directory contains sample input files for the Rogue Valley region in Oregon. These inputs can be modified or replaced to investigate the impacts of policy changes or to model a different region.
- The directory contains multiple files and subfolders:
![](wiki_images/scenario_directory.png)

`run_model.R` is the main script for running the model. This script calls the various modules that make up the overall model. The user may modify the script to call desired modules:

![](wiki_images/run_model_script.png)

The `defs` directory contains five model definition files as described in [Model Definition Files](https://github.com/VisionEval/VisionEval-Docs/blob/master/tutorials/verspm/Inputs_and_Parameters.md):

![](wiki_images/defs_directory.png)

The `inputs` directory contains various CSV files that are inputs to different modules. Each module requires a unique set of input files. To learn about the different input files and how they can be modified for your desired testing, see [Inputs_and_Parameters](https://github.com/VisionEval/VisionEval-Docs/blob/master/tutorials/verspm/Inputs_and_Parameters.md/#input-files):

![](wiki_images/input_directory.png)

<a href="#top">Go To Top</a>

[Next Section: Run the Model](run-the-model)