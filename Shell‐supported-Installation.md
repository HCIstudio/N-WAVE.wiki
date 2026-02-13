The shell-supported installation is based on the manual installation but performs a requirements check and downloads most of the dependencies itself.
The only requirement that needs to be installed manually is MongoDB as automating that is currently outside of the project's scope.

### Requirements:
The following components are required for running N-WAVE:
- MongoDB v5 or higher (you may download it [here](https://www.mongodb.com/try/download/community))

### Downloading N-WAVE:
- Download the [shell-supported version of N-WAVE](https://github.com/HCIstudio/N-WAVE/tree/shell-execution)
- Unzip the downloaded Zip-file in a location of your choice
- Optionally: Rename backend/env.example to backend/.env and modify it to your liking

### Running N-WAVE:
In the project root two scripts are located - one for Windows, one for Linux
- For Windows: right-click _start-nwave.ps1_ and click on _Execute with PowerShell_
- For Linux: Grant execute rights through $**chmod +x start-nwave.sh**, then run _start-nwave.sh_

### Stopping N-WAVE:
In both the front- and backend terminal press Ctrl+C to terminate.
