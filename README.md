INSTRUCTIONS TO RUN THE PROGRAM:
1) Environment Requirements
To evaluate the project, ensure the following tools are installed and configured:
Flutter SDK (latest stable version)
Android Studio with Android SDK
A connected Android device or emulator
Internet connection (required for Firebase database testing)
Verify setup by running:
flutter doctor

2) Setup Instructions
Clone repository:
git clone <repository-link>
cd seawater_intrusion
Install dependencies:
flutter pub get

3)Firebase Configuration (Optional Validation)
For database testing:
Create Firebase project
Register Android app
Download google-services.json
Place inside:
android/app/
If skipped, system still runs in simulation mode.

4)Running the Application
flutter ru
Application launches automatically and loads dashboard.

5)Functional Execution Flow
During runtime, system performs:
Generates simulated environmental data
Processes values through prediction logic
Calculates risk level
Displays results on dashboard
Stores data in cloud (if enabled)

6)Testing Controls
The interface provides test modes:
Safe Mode: normal conditions
Danger Mode: critical conditions
Demo Mode: continuous simulation
These allow validation of prediction logic and UI response.

7)Evaluation Checklis
Reviewers should verify:
Real-time updates
Prediction responsiveness
UI performance
Stability (no crashes)
Data storage (if Firebase enabled)
Correct system flow

8)Expected Output
Successful execution displays:
Live sensor readings
Status indicator (Safe / Warning / Danger)
Functional test buttons
Continuous updates

9)Validation Result
If functioning correctly, the system demonstrates:
End-to-end pipeline execution
Integrated architecture
Machine learning inference
Mobile deployment
Real-time monitoring simulation

Technical Contribution
SaltGuard validates that environmental monitoring systems can be built using integrated simulation, predictive analytics, mobile interfaces, and cloud storage, forming a scalable foundation for real-world coastal monitoring solutions.

No additional configuration beyond listed steps is required. The project is self-contained and designed for quick evaluation and demonstration.




