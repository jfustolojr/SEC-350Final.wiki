# [Sidecars](https://github.com/jfustolojr/SEC-350Final/wiki/Logging-Windows#graylog-sidecar)

# Inputs 
This is how logs come into graylog
## How to Create an Input
1. Go to System>Inputs
2. Choose Input (ex. Beats)
3. Bind address 0.0.0.0 with [port]

# Streams 
These help you create log filters, helps look for specific logs
## How to Create a Stream
1. Start with a log you want to build a stream off of (ex. Failed Logons for DC's)
2. load a message that will help build a stream (failed logon log)
3. Add Stream Rule
  a. Add rules that will match your preloaded message, and not match ones you do not want (ex. event code match 4625, logon type 2, and source must be a DC)
4. Turn on Stream and Use it 
5. Confirm logs match stream or add more rules

# Dashboards
There are many ways to create a dashboards - they are a convenient way to display log information. The best way to create a good dashboard is start with a working Stream. This will limit your logs to what you are interested in and want to see. Below is an example of Failed Logons to DC's
## How to Create a Dashboard
### Part 1 - Widget & Filter
1. Select Dashboards>Create
2. Click the plus on the left hand side, and select Aggregation
3. Edit the Widget
4. Use the Failed Logon Stream as search filter
5. Apply Changes
6. Save as - Initial save for dashboard
### Part 2 - Display and Visuals
There are several ways to view logs in Dashboards for this example we will use Single Number Display, Bar Graph, and Pie Chart.
1. Edit the widget (We are going to work bottom to top for edits)
2. Under Visualization, Choose either Single Number, Bar Graph, or Pie Chart.
3. Add Metrics and Choose Count (Optionally name it)
4. Group By is going to be different depending on your Visualization. It is best to have log open so you can reference it
    * Single Number you do not need one as it will count all Failed Logons
    * Bar Graph & Pie Chart you can group by Username or Source 
5. There are many other ways to view logs such as data tables. 
