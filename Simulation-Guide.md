This guide explains the details of the simulation.

## Landing Page | http://localhost:3000/
This is the landing page. If there are no reports to be displayed, then you will be greeted with a welcome message. If there are reports, then you will instead be greeted with the Acceptance Reports from the Report Dashboard.

## Creating a Simulation | http://localhost:3000/home
This page hosts the Requirement ID input. You are able to select options from Requirement ID. The selected Requirement ID will display its title and description.

## Starting Scenario Configuration | http://localhost:3000/simulation
This step allows you to set up the environment conditions for your simulation.

### Configuring the Environment
- **Wind Type:** Choose the type of wind condition for the simulation:
    - **Constant Wind:** Simulates a steady wind in a single direction.
    - **Turbulent Wind:** Introduces varying wind speeds and directions to simulate more unpredictable conditions.
    - **Wind Shear:** Represents sudden changes in wind speed or direction, which can be critical for testing sUAS stability.
- **Wind Direction:** Select the direction from which the wind will blow, e.g., NE (Northeast).
- **Wind Velocity (m/s):** Specify the wind speed in meters per second to match the desired environmental conditions.
- **Location:** Enter the Latitude and Longitude to set the starting point of the simulation. You can also adjust the Altitude as needed.
- **Time of Day:** Input the time of day in a 24-hour format to adjust the lighting conditions during the simulation, affecting visibility and environmental factors.

---

### Configuring the Mission
This step allows you to configure the drones and their missions.

#### Adding Drones and Missions
- **Number of sUAS:** Specify the number of Small Unmanned Aircraft Systems (sUAS) to be included in the simulation by adjusting the quantity.
- **Drone Details:** For each drone, configure the following:
    - **Name:** Assign a unique name to each drone (e.g., "Drone 1").
    - **Mission Type:** Select the mission path the drone will follow:
        - **Square Path:** The drone will follow a square-shaped flight pattern.
        - **Circular Path:** The drone will follow a circular-shaped flight pattern.
    - **Drone Type:** Choose the type of drone (e.g., Multi Rotor).
    - **Home Location:** Set the starting location for each drone using Latitude and Longitude coordinates.
    - **Height:** Define the altitude at which the drone will operate, measured in meters.

#### Sensor Configuration
- **Camera:** Enable or configure the camera for the drone to capture visual data during the mission.
- **Barometer:** Use the barometer to measure altitude changes and pressure levels.
- **Magnetometer:** Activate the magnetometer for orientation sensing relative to Earth’s magnetic field.
- **GPS:** Enable GPS for precise location tracking and navigation during the mission.

---

### Configuring Test Properties
This step allows you to set the parameters that will be monitored during the simulation.

#### Test Properties
- **Collision:** Enable this option to test if a drone collides with other drones or the environment during the simulation.
- **Landing:** Monitor the drone's landing performance.
- **Drift:** Check if the drone remains within the acceptable drift range from its planned path.
- **Airspace:** Ensure that the drone operates within designated airspace.
- **Separation:** Monitor the distance between drones to avoid collisions.
- **Battery:** Track the battery status of the drones to prevent mid-flight power failures.

---

### Fuzzy Test Configuration
Use this tab to simulate varying conditions for testing the robustness of the drones.

- **Time of Day:** Enable this to run tests under different lighting conditions by varying the time of day.
- **Position:** Test the drone's performance when starting from different positions.
- **Wind:** Simulate changes in wind conditions, testing the drone's response to varying wind speeds and directions.

---

## Viewing the Reports | http://localhost:3000/report-dashboard
Upon clicking "Finish," the simulation will begin, and you will be redirected to the Report Dashboard. This page provides access to view the results of your simulation batches.