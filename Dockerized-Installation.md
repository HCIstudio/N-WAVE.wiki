This page helps to install and start N-WAVE through Docker containers.
### Requirements
As the name suggests, [Docker](https://www.docker.com/products/docker-desktop/) needs to be installed on your device.
To run N-WAVE the Docker Engine needs to be running - so open Docker Desktop when starting N-WAVE and leave it open.

### Downloading N-WAVE
- Download N-WAVE by getting one of the [releases](https://www.docker.com/products/docker-desktop/) from the GitHub Repository.
- Unzip the downloaded Zip-file in a location of your liking
- _Optionally: Modify the .env-file in the root directory_

### Running N-WAVE
- Open a terminal and navigate into the project's root directory
- Run $**docker compose up -d** (This will start the required containers)
<img width="655" height="256" alt="image" src="https://github.com/user-attachments/assets/4e968ed0-abfc-4a57-80cb-0ea6d1e55edb" />

### Stopping N-WAVE
- Stopping N-WAVE: $**docker compose stop**
- Stopping N-WAVE & removing all data: $**docker compose down -v**
<img width="636" height="163" alt="image" src="https://github.com/user-attachments/assets/fd56679c-064e-4f35-8ead-4d49777e377f" />
