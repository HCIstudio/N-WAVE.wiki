**### Attention: This guide uses an old stable version of N-WAVE, any new features implemented can not be used through this method of installation.**

### Requirements:
The following components are required for installation:
- MongoDB v5 or higher (you may download it [here](https://www.mongodb.com/try/download/community))
- Node.js v18 or higher (to check run $**node --version** in a terminal or get node.js [here](https://nodejs.org/en/download))
- pnpm or npm (to check run $**pnpm --version** in a terminal or get pnpm [here](https://pnpm.io/installation))

### Downloading N-WAVE:
- Download the [original N-WAVE](https://github.com/HCIstudio/N-WAVE/archive/refs/heads/backup.zip)
- Unzip the downloaded Zip-file in a location of your choice
- Optionally: Rename backend/env.example to backend/.env and edit to your liking

### Running N-WAVE:
Running N-WAVE requires running both the front- and the backend seperately.
To run the frontend:
- Open a terminal and navigate into N-WAVE/frontend
- **!!!If this is your first time running N-WAVE**: run $**pnpm install**
- Run $**pnpm dev**
You should see something like this:
<img width="439" height="134" alt="image" src="https://github.com/user-attachments/assets/f49afeb9-6365-4257-a66e-db978239f9af" />

To run the backend:
- Open a terminal and navigate into N-WAVE/backend
- **!!!If this is your first time running N-WAVE**: run $**pnpm install**
- Run $**pnpm dev**
You should see something like this:
<img width="422" height="131" alt="image" src="https://github.com/user-attachments/assets/7a706745-5ba2-4890-9185-5cf9921d0f64" />

### Stopping N-WAVE:
In both the front- and backend terminal press Ctrl+C to terminate.