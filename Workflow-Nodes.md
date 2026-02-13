### Introduction
There are three groups of workflow nodes, each with their own set of functionalities.
We will explain all of them in detail.

## Input Nodes
Input nodes are used to provide data to the workflow. As of the moment, this can only be done through files. To do so, simply select the “File Input”-node and click on the _Upload File(s)_-button once the node appears on the canvas. 
Currently all file types are accepted, however some extraordinary ones may not produce any useful results. Choosing the right filetype is left as an exercise for the user. 
There is also no limit to file size or how many files you can upload to a node, but appropriate response by the application should be expected upon exceeding reasonable limits.
Note that input nodes can only be connected to other nodes once a file has been uploaded.

## Processing Nodes
### Filter
The filter node takes in a set of files and a string of characters. It then filters the files based on the string and removes all lines where the string is not present.
Different filter modes can be selected, all of them being case-insensitive:
- **Contains**: Only accepts lines that contain the string at any point.
- **Starts With**: Only accepts lines that start with the string.
- **Ends With**: Only accepts lines that end with the string.
- **Matches (Regex)**: Only accepts lines that match the regex somewhere.

### Map
The map offers two modes: Change Case & Replace Text
**Change Case** changes the case of all letters within the input data provided:
- **Uppercase**: changes all letters to upper-case
- **Lowercase**: changes all letters to lower-case
**Replace Text** takes in two string of characters and replaces each occurrence of the first with the second.

### Merge
Merge combines all input data provided through a separator. Only data of the same filetype shall be merged and the output file created is of the same type.

### Process
The process node allows you to execute scripts through nextflow processes.
For more information regard the [nextflow documentation on processes](https://www.nextflow.io/docs/latest/process.html).

### FastQC
The FastQC node creates a quality cotrol report on sequenced reads in DNA analysis.
As input it receives a set of FASTQ files and provides three output slots:
- **FastQ**: Forwards the FASTQ input files
- **ZIP Archives**: Returns a detailed QC report as a zip archive
- **HTML Reports**: Creates a HTML document as an easy access visual report
FastQC can be configured manually through the following parameters:
- **Format**: Allows you to force input file format if it cannot be detected automatically.
- **Threads**: Enables parallel processing
- **K-mer size**: Set k for K-mer frequency analysis
The following advanced options are in place:
- **Disable grouping**: Disables grouping of bases for reads with base pair count > 50
- **Adapters file**: Set a custom adapters file path to check sequences against adapter
- **Limits file**: Set a custom limits file path to edit QC criteria
Furthermore it is possible to set a custom docker container image, its resource consumption and runtime limit.

### Trimmomatic
Trimmomatic is used to trim reads in FASTQ-files.
For that it takes in FASTQ-files and a QC report to determine trimming parameters.
It outputs 2-3 things depending on the configuration:
- **Trimmed**: A file containing all successfully trimmed reads
- **Unpaired**: Rreads from paired-end mode where the partner read was discarded
- **Logs**: Information about Trimmomatic configuration and execution
Trimmomatic can be configured manually through the following parameters:
- **Leading**: cut bases from start of read (5’ end) if quality is below Leading threshold
- **Trailing**: cut bases from end of read (3’ end) if quality is below Trailing threshold
- **Sliding Window**: Consists of A:B where A is the Window size and B the quality threshold, slides over read and cuts read at window start if average quality in the window drops below threshold
The following advanced options are in place:
- **Adapter file**: Contains a list of adapters (base sequences) that are present in a read unintentionally and need to be removed
- **Custom Steps**: Customize Trimmomatic further by setting more parameters
- **Phred Score**: Change how qualities are measured (for more information, see [here](https://people.duke.edu/~ccc14/duke-hts-2018/bioinformatics/quality_scores.html))
Furthermore it is possible to choose from a set of docker containers for Trimmomatic execution and set resource consumption and runtime limit.

## Output Nodes
The “Display Output”-node takes in a workflow’s result and creates visual output.
It also allows for downloading all input data either through Single file download (the downloaded filetype may be changed) or through merging the output of all files to a txt. 
Note that the downloaded filetype can not be changed when selecting all files for viewing.
Changing the filetype does not affect the output’s content. The displayed output will also be saved as a file of the chosen filetype to the project’s directory.
