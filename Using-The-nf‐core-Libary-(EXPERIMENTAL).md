### !!! Warning: This feature is experimental and may not work as intended !!!

## Introduction to the library
The nf-core library contains a list of modules users can install and use out of the box.
The library is located on the top of the node list in every workflow, it looks like this:

<img width="973" height="747" alt="grafik" src="https://github.com/user-attachments/assets/12d4ae03-3659-4ec6-ab89-4311fcd578db" />

N-Wave uses an adapter that makes nf-core modules runnable in N-Wave. Since many modules feature complex configurations or processing chains not all nodes may work as intended.
A lot of nodes can automatically be installed by clicking the green **Install Button** to the right.
Some nodes can not be installed automatically as they are missing metadata and require a manual adapter to be implemented in N-Wave. 
For most modules links to documentation and source code are available.
Installed nodes will appear in the node list and persist across N-Wave restarts.

## An Example Of A Module
[aardvark_compare](https://nf-co.re/modules/aardvark_compare/) is "A tool to evaluate variant calling performance by comparing a query VCF against a truth VCF". Its node representation in N-Wave looks like this:

<img width="1365" height="600" alt="grafik" src="https://github.com/user-attachments/assets/d6ed9a06-6742-48fa-bfe3-f6743bbb0ca7" />

Inputs and outputs are inferred from the module's metadata. As nf-core does not properly pass settings, nf-core modules can only be configured by adding config flags in the **Extra arguments **section of the settings panel. Hints at what settings might be available are listed below that settings section in **Argument references**.

## Adding Manual Adapters
WIP