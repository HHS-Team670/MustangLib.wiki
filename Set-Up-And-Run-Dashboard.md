# Set Up & Run Dashboard
#### Authors: Armaan, Aditi
#### Date: 7/7/23


- Navigate to Dashboard 20xx folder in 20xx-Robot repository using the terminal

 ## Running locally for testing

1. Run command python3 -m pynetworktables2js --robot=127.0.0.1 to start the client that will write data to NetworkTables

2. Go to localhost:8888 in a new browser window

3. Open up Glass, start a server with the following settings

![Dashboard Server Settings](dashboardserversettings.png)

- See the values updating in Glass to ensure Dashboard is behaving as intended

![Example Values](ExampleDashboardValues.png)

## Running dashboard with the robot

1. Connect to robot wifi

2. Run the same command in step 1 (on Running locally for testing) with the IP address changed to 10.6.70.2

3. Go to localhost:8888 in a new browser window

4. Open up SmartDashboard to ensure values are updating correctly (either use the shortcut on the team Driver laptop or run npm start in the dashboard folder)
