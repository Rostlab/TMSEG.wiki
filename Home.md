# TMSEG2
======

Stable version: `2.1.0`

TMSEG (TransMembrane SEGmentation) is a tool which segment the protein into differents parts: membrane, ... It uses a model to predict the segmentation.

Compatible with Java 8 (current release) and Java 7.

## HOWTO Install
### On all platforms:
* Make sure git-lfs is installed ($ git lfs init)
* If not (the preceding command tool does not gives you "git lfs initialized"), please download it
* Clone the repository
* Installation is ended!


_Git-lfs installation_
* Navigate to git-lfs.github.com and click Download.
* On your computer, locate the downloaded file.
* Unzip the zip file and double click on the file called install.bat (windows) or install.sh (Linux).
* Open Git Bash (windows). / Open the command line (Linux)
* Verify that the installation was successful:

> $ git lfs init

> git lfs initialized

## HOWTO Run, Basics
To run the project, please use the following command:

java -jar tmseg.jar -i examples/query.fasta -p examples/query.pssm -o query.out

### Input
* -i Input FASTA file/folder
* -p Input PSSM file/folder

### Output
* -o Output file/folder (human readable)
* -r Output file/folder (raw prediction scores)

### Option
* -m FLAG if set, do multi-job (interpret input/output paths as folders)
* -x FLAG if set, a previous prediction is processed (must be supplied in FASTA file)
* -t FLAG if set, only the topology prediction is performed (-x must be set)


### Expected Results
For the preceeding query, you are supposed to have in your query.out file:

> SEGMENT	START	END

> OUTSIDE	1	9

> [...]

>sp|Q60019|NQO8_THET8 NADH-quinone oxidoreductase subunit 8 OS=Thermus thermophilus (strain HB8 / ATCC 27634 / DSM 579) GN=nqo8 PE=1 SV=1

>MTWSYPVDPYWMVALKALLVVVGLLTAFAFMTLIERRLLARFQVRMGPNRVGPFGLLQPLADAIKSIFKEDIVVAQADRFLFVLAPLISVVFALLAFGLIPFGPPGSFFGYQPWVINLDLGILYLFAVSELAVYGIFLSGWASGSKYSLLGSLRSSASLISYELGLGLALLAPVLLVGSLNLNDIVNWQKEHGWLFLYAFPAFLVYLIASMAEAARTPFDLPEAEQELVGGYHTEYSSIKWALFQMAEYIHFITASALIPTLFLGGWTMPVLEVPYLWMFLKIAFFLFFFIWIRATWFRLRYDQLLRFGWGFLFPLALLWFLVTALVVALDLPRTYLLYLSALSFLVLLGAVLYTPKPARKGGGA

>222222222HHHHHHHHHHHHHHHHHHHHHHHHH111111111111111111111111111111111111111111111HHHHHHHHHHHHHHHHHHHHHHH2222222222222222222HHHHHHHHHHHHHHHHHHHHH111111111111HHHHHHHHHHHHHHHHHHHHHHH222222222222222HHHHHHHHHHHHHHHHHHHHHH1111111111111111111111111111HHHHHHHHHHHHHHHHHHHH22222222HHHHHHHHHHHHHHHHHHHHHHH1111111111111111HHHHHHHHHHHHHHHHHHHHHH2HHHHHHHHHHHHHHHHHHHHHH11111111111

The first part tells you how is he protein segmented, the second gives you the name of the protein.

## Method Description
### Authors
TMSEG was written by Michael Bernhofer <michael.bernhofer@mytum.de>.

### Publications
### Description (ML ? )
### Training / Test Data
    ...

## Evaluation

## Perhaps:
### Performance measures used (F1 ?, Accuracy ?, ROC Curve ?, ...)
### Comparison with other tools
    ...

## Application flow

see [This chart](Application Flow.pdf)