Welcome to the TMSEG wiki!
# TMSEG2
======

Stable version: `2.1.0`

TMSEG (TransMembrane SEGmentation) is a tool which segment the protein into differents parts: membrane, ... It uses a model to predict the segmentation.


## HOWTO Install
### On Linux:
* Make sure git-lfs is installed ($ git lfs init)
* If not (the preceding command tool does not gives you "git lfs initialized"), please download it
* Clone the repository
* Installation is ended!


_Git-lfs installation_
* Navigate to git-lfs.github.com and click Download.
* On your computer, locate the downloaded file.
* Unzip the zip file and double click on the file called install.bat.
* Open Git Bash.
* Verify that the installation was successful:

> $ git lfs init

> git lfs initialized


### On Windows




### On MAC
As we do not use MAC, we cn not provide any information for this case.

## HOWTO Run, Basics
To run the project, please use the following command:

java -jar tmseg.jar -i examples/query.fasta -p examples/query.pssm -o result.out

### Input
* -i
* -p

### Output
* -o
* -r

### Expected Results
For the preceeding query, you are supposed to have:
    ...

## Method Description
### Authors
### Publications
### Description (ML ? )
### Training / Test Data
    ...

## Evaluation

## Perhaps:
### Performance measures used (F1 ?, Accuracy ?, ROC Curve ?, ...)
### Comparison with other tools
    ...
