This guide assumes that N-WAVE is currently running on your system.

## Accessing N-WAVE
To access N-WAVE, simply open [localhost:5173](http://localhost:5173/) where 5173 is the frontend port (If you changed the port manually through the .env file, open localhost:CUSTOM_PORT instead)

## Importing A Workflow
As of February 2026, importing a workflow is not supported.

## Creating A Workflow
To create a new workflow, simply click “New Workflow” on the home screen of N-WAVE.
You will then see a blank canvas to which you can add nodes by pressing the “+”-Sign in the top right corner of the screen. 
To return to the home screen, rename, download and run the workflow use the bottom bar. 
Double-clicking a placed node opens up a menu to modify the nodes behavior.
An explanation as to how each node works can be found [here](https://github.com/HCIstudio/N-WAVE/wiki/Workflow-Nodes).

## Executing & Monitoring A Workflow
To execute the workflow, simply click the green button in the bottom bar.
An execution panel will appear and provide information on the status of the workflow run, detailing the status of each workflow node and the overall progress.

## Retrieving Workflow Results & Logs
To fetch results in case of success or logs in case of a failed run, open the project’s root directory in a file explorer. 
The relative paths of logs and results from the project’s root are as follows:
- Results: N-WAVE/backend/results/%WORKFLOW_ID%/results
- Logs: N-WAVE/backend/results/%WORKFLOW_ID%/nextflow/.nextflow.log

where %WORKFLOW_ID% should contain the name of the workflow in question. 
