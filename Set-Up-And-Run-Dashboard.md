# Set Up & Run Dashboard
#### Authors: Armaan, Aditi, Justin H
#### Date: 7/14/23




 ## Running locally for testing

1. Navigate to `Dashboard-20xx` folder in `20xx-Robot` repository using the terminal

2. Run command `python3 -m pynetworktables2js --robot=127.0.0.1` to start the client that will write data to NetworkTables

3. Go to `localhost:8888` in a new browser window

4. Open up Glass, start a server with the following settings

![Dashboard Server Settings](images/dashboardserversettings.png)

5. Ensure the values are updating in Glass.

![Example Values](images/ExampleDashboardValues.png)

## Running dashboard with the robot


1. Navigate to `Dashboard-20xx` folder in `20xx-Robot` repository using the terminal

2. Connect to Robot WiFi

3. Run the same command in Step 2 (on "Running locally for testing") with the IP address changed to `10.6.70.2`

4. Go to `localhost:8888` in a new browser window

5. Open up SmartDashboard to ensure values are updating correctly (either use the shortcut on the team Driver laptop or run `npm start` in the dashboard directory)
