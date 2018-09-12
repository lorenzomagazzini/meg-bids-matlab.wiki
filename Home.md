# MEG-BIDS MATLAB

Welcome to **meg-bids-matlab**, a collection of MATLAB functions to implement the [MEG-BIDS](https://doi.org/10.1101/172684) specification ([BIDS 1.1.0](http://bids.neuroimaging.io/bids_spec1.1.0.pdf)).


## Example script

An example script illustrating how to use these functions is included (`convert2bids_examplescript`).

Let's suppose that your raw MEG and anatomical MRI data is stored in */example/data/raw* and you want to create a BIDS dataset in */example/data/bids*.

Let's start with the NBack task of participant "example001". 

1. Convert the raw MEG dataset (*/example/data/raw/example001_nback.ds*)
  * Specify `bids` structure fields (e.g., 'participant_label', 'task_label', etc.)
  * Generate full path to MEG-BIDS dataset (see `help rename_meg2bids`)
  * Copy raw MEG dataset to BIDS directory, following the BIDS naming convention (see `help write_meg2bids`)
2. Convert original NIfTI file (*/example/data/raw/example001.nii*)
  * Specify `bids` structure fields (e.g., 'participant_label', 'modality_label', etc.)
  * Generate full path to BIDS NIfTI file (see `help rename_nii2bids`)
  * Copy original NIfTI file to BIDS directory, following the BIDS naming convention (see `help write_nii2bids`)
 

## Functions

To understand the behaviour of each individual function, see their `help` in MATLAB.

To convert a MEG dataset, see:
```matlab
help rename_meg2bids.m
help write_meg2bids.m
```

To convert an MRI NIfTI file, see:
```matlab
help rename_nii2bids.m
help write_nii2bids.m
```