#  DCS World Navigraph Simlink Source

This DCS Export Hook exports live mission data to the Navigraph Charts App (Navigraph Unlimited Subscription required).

For more information about Navigraph, Charts and Simlink, see [Navigraph.com](https://navigraph.com/)

## Ownship Telemetry
Navigraph Charts shows ownship position, flight path, and other various useful flight data.

<img width="1156" height="845" alt="image" src="https://github.com/user-attachments/assets/474d0e69-febb-4844-9a8f-e9c5b3110f63" />

> [!WARNING]
> If playing multiplayer, Ownship Export needs to be enabled by the server host for this feature to be available.

## Local Traffic
The Script also exports traffic flying around you, but only matching coalition, and neutral units are shown.

<img width="1203" height="851" alt="image" src="https://github.com/user-attachments/assets/e897721e-697f-4cea-ae05-83bc6d24a795" />

> [!WARNING]
> If playing multiplayer, Object Export needs to be enabled by the server host for this feature to be available.

## Install Instructions

### 1. Download latest Github Release

* Go to [Releases](https://github.com/Caffeine-Simulations/Navigraph-Simlink-for-DCS/releases)
* Look for the blue "latest" bubble, it should be at the top. (See image below)
* Download `DCS-Navigraph-Simlink-vX.X.X.zip`

<img width="1252" height="467" alt="image" src="https://github.com/user-attachments/assets/1b436cbf-c6c6-41f2-b86a-b386c9578863" />

### 2. Extract Files to Saved Games Folder

* Go to your download location, and extract the 3 files.
* Navigate to your Saved Games Folder, find `DCS/` or `DCS.openbeta` then navigate to `Scripts/Hooks`
* Paste the 3 files into the Hooks folder. Reference the image below

<img width="1077" height="267" alt="image" src="https://github.com/user-attachments/assets/30923ce3-3bcf-4041-b87f-442e7d27949d" />

### 3. Start DCS
* Close DCS if it was still running
* Ensure Simlink V2 is running
* Start DCS, and load a mission, then enable simlink in Navigraph Charts.

### 4. Verify Installation
Open simlink v2, start an instant action or any local mission, and check if DCS World is listed as a third party source.

<img width="359" height="435" alt="image" src="https://github.com/user-attachments/assets/2a774984-7204-42d3-937d-86c09721ce7b" />

Telemetry can be enabled in just a few clicks. Ownship Telemetry is enabled by clicking the button in the orange box.
Traffic can be enabled by clicking the two buttons in the red boxes.

<img width="801" height="624" alt="image" src="https://github.com/user-attachments/assets/779b9f93-c8b0-4cd7-a9b1-ab38a6ca6946" />
