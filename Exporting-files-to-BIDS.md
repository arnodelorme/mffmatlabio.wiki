In this tutorial, we will see how to export files to BIDS.

First the [bids-matlab-tools](https://github.com/sccn/bids-matlab-tools) plugin of EEGLAB must be installed. This can be done from the EEGLAB plugin manager (EEGLAB menu item "File > Manage EEGLAB extensions"). 

Once the plugin has been installed, an EEGLAB study must be created. We will be using [this collection](xxxxx) of 20 MFF files (the final BIDS exported version that contain all documentation about this experiment is available on [Openneuro](xxxx)).

After downloading the files above (the version of the files before conversion to BIDS, we need to import them in EEGLAB and create a STUDY).

Use EEGLAB menu item **File > Import data > Using EEGLAB functions and plugins > From EGI/Phillips .mff file**. Select a collection of files as shown below. Note that selecting a collection of file is only possible when they are in the same folder.

![](bids_mff_folder.png)

Because more than one file is being selected, the import function will then ask you if you want to automatically save datasets. Answer "Yes" to that question, otherwise you will not be able to create a valid EEGLAB STUDY using these datasets.

![](bids_mff_save.png)

