This guide explains how to run the application once it is already set up. It covers starting the backend, frontend, and simulation components.

# Overview
The application consists of three main parts:

- **Unreal Engine Application:** For visual simulations through Executable mode.  
- **Backend:** Runs the server that processes data and communicates with the Unreal Engine simulation.  
- **Frontend:** Provides the user interface to interact with the application.

# Step 1: Running the Unreal Engine Application
1. Locate the `Blocks.exe` file that you downloaded and extracted earlier.
2. Double-click `Blocks.exe` to run the simulation.
    - This does not require Unreal Engine to be installed and provides a ready-to-use simulation environment.

# Step 2: Starting the Backend Server
1. Navigate to the backend folder where the application files are stored.
2. Activate the virtual environment:
- Windows:
```powershell
source venv/Scripts/activate
```
- Mac:
```bash
source venv/bin/activate
```
3. Start the backend server by running:
```
python ./PythonClient/server/simulation_server.py
```

# Step 3: Starting the Frontend Server
1. Navigate to the frontend folder of the project.

2. Start the frontend server with the following command:
```
npm start
```

3. Access the User Interface:
    - Open a web browser and navigate to http://localhost:3000 (or the URL displayed in your terminal).
    - This interface allows you to interact with the simulation, view data, and control the backend.

# Step 4: Using the Application
1. Control and View the Simulation:
    - Use the web interface to interact with the simulation.
    - You can monitor data and make adjustments as needed from the interface.
2. Monitor Backend Logs:
    - Keep the terminal running the backend server open to see any logs or status messages.
3. Shutting Down:
    - To stop the simulation, simply close the Blocks.exe window.
    - To properly shut down the backend and frontend, you need to kill the ports they are using.