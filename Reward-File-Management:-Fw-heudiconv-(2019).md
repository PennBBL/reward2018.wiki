# Overview

The reward dataset is a large dataset with various MRI scan protocols, clinical protocols, and reward-related tasks. The purpose of fw-heudiconv'ing this dataset is to properly the scan directory structure into a <a href="https://bids.neuroimaging.io/bids_spec.pdf">BIDS-compliant</a> directory structure so that the pre-processing step will be more seamless. This is done through the process of <a href="http://reproducibility.stanford.edu/bids-tutorial-series-part-2a/">heudiconv</a> -- in this case, fw-heudiconv since the reward dataset is now on Flywheel.

The scans in each sub-project in the reward dataset are summarized in the csv <a href="">rewardScans2019.csv</a>.

The main steps in fw-heudiconv'ing the reward dataset include the following:
1. Make sure all the dicoms in Flywheel are converted into nifti's.
2. Figure out which scans are in each sub-project and a heuristic to determine how to sort the scans.
3. Create a python script that specifies this heuristic and proper file name.
4. Validate that at least one subject in each of the sub-projects has a BIDS compliant directory structure using <a href="">BIDS validator</a>.

# Fw-heudiconv steps in detail

### 1. Convert all dicoms to nifti's.

### 2. Find scan information in each sub-project.

### 3. Create a heuristic python script.

### 4. Run fw-heudiconv.

For each sub-project of the reward dataset, we individually ran fw-heudiconv using the following command: 

`fw-heudiconv-curate --project 'Reward2018' --heuristic '{heuristic_python_script}' --session '{sub-project_name}'`,

where {heuristic_python_script} was the script corresponding to each sub-project and {sub-project-name} is the sub-project's name (see step 3 for name of script corresponding to sub-project).

### 5. Aftermath clean up.

After fw-heudiconv'ing the reward dataset, we noticed there were multiple T1's in the sub-projects NEFF2 and NODRA. To address this issue, we deleted T1 scans that were navigators and scans with the sag_mpr protocol (sag_mpr refers to an early MGH scan protocol). Because the heuristic python scripts used had already sorted these scans as different acquisitions with the label `acq-nav` and `acq-sag`, we used the script <a href="">rewardT1CleanUp_20190612.py</a> to pinpoint files with the label `acq-nav` and `acq-sag` and delete them. 

The niftis of scan types with multiple scans (e.g., multiple scans of run 1 of a task) were cleaned up by deleting the scan that was not used. These are noted in Flywheel for the corresponding acquisitions.