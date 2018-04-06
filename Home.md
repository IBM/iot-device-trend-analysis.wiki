# Short Name
IoT Device Trend Analysis App


# Short Description
Create an application to view trends of IoT device data across days and other statistical plots to analyze the data.


# Offering Type
Emerging Technologies


# Description
IoT devices can create a lot of data in short period of time.  The IBM Watson IoT Platform offers great extensions to storing the data directly into a database on your IBM Cloud.  Once you have configured storage of your IoT data into a database, you can create an application to analyze and view your data through plots.  

In this code pattern, we setup a Cloudant database to receive IoT data and then create an application to view and analyze the data.  The application uses a python backend which reads and performs analysis on the data and sends to a javascript frontend where the application uses plotly js to create interactive plots for the data.  These plots include viewing raw data across days, viewing hourly stats and trends, comparing devices data and viewing any correlation plots.


# Author
* [Raheel Zubairy](https://www.linkedin.com/in/raheel-zubairy-36614416/)


# Code
* https://github.com/IBM/iot-device-trend-analysis


# Try the app
* http://slam-iot-analytics.mybluemix.net/


# Video
* https://youtu.be/AVD99LVwnKE


# Overview
The IoT data is growing and companies are continuously looking for ways to analyze the data. Stakeholders for IoT devices would like to view trends of devices to see data value increasing over time or decreasing over time. It would be great to view any patterns in the data like higher values on certain periods of time, and seeing any anomalies in data that does not seem to fit.

In this code pattern, we will create an application to view plots and trends of IoT Devices.  This would assist the data scientist deciphering the Iot data to find insights into the behavior of Iot devices across time.  The plots include viewing device data for a day and across days, viewing hourly stats and trends, comparing device stats across days and viewing correlation among device fields. The application uses plotly js for creating interactive plots which can be enhanced, saved and updated by the user.

When the reader has completed this code pattern, they will understand how to:

* Store Iot data directly into a Cloudant database from the Iot platform
* Create an application to read and analyze the Iot data from Cloudant db
* Use plotly js to create visualization

# Architecture

(In Readme)

# Flow
1. The Iot data is stored in Cloudant database as daily buckets
2. The data from Cloudant is used to create plotly visualizatons
3. The plot is displayed through the Web UI based on user requests
4. The user can view the plots and perform analysis on each plot through the web UI

# Included components
+ [IBM Watson IoT Platform](https://console.bluemix.net/registration/?target=/catalog/services/internet-of-things-platform)
+ [Cloudant](https://www.ibm.com/analytics/us/en/technology/cloud-data-services/cloudant/)
+ [Plotly js](https://plot.ly/javascript/)

# Featured technologies
* IoT
* Databases
* IBM Cloud

# Blog(s)

Analyze IoT data visually through an application

-by Raheel Zubairy

The Internet of Things is a top 5 tech impacting business over the next 5 years.  Iot is growing across industries with major sectors including manufacturing, utilities, transportation and retail.  The areas include consumer experience, operations and assets, and connected products and services.  Business's success will depend on how they manage and analyze their Iot devices to create competitive edge for their organization.

The IBM Watson Iot Platform provides a great platform to manage devices and store device data in a database of your choice. In the code pattern [Iot device trend analysis](https://developer.ibm.com/code/patterns/) we will setup IBM Watson Iot Platform to store our device data into a Cloudant database, from where we will create an [application](http://slam-iot-analytics.mybluemix.net/) on top to view iot device data and trends through statistical plots.  The application reads the data from the Cloudant database and performs json parsing and analysis through a python backend and returns data to the frontend where plotly js is used to create the plots for the data.

The plots include viewing raw device data fields across days and plots including analysis to view trends and statistics on the device fields.  To get the hourly stats and trends, we look at the max, min and average for the device field every hour to capture not only the moving average, but also any peaks in the data.  Then we can determine the trend by looking at change in these values between hours.  Any value over 0 would represent an increasing trend, while values under 0 will represent a decreasing trend. The anomalies in data of an unexpected peak are seen as a big positive and negative bar in the trend. The application also includes plot to compare device data stats by using a box plot for each device's field data. Here we can compare across days the median, first quartile, third quartile, max and min. A third plot included in the application allows to view any correlation among fields for a device across days.

As the area of Iot data analytics and science grows, developers can create interactive applications for their data. This code patterns shows how easily you can integrate the IBM Watson Iot Platform to capture device data into a database for analysis and create visualization of the data through plot library such as plotly js.


# Related Links
* https://www.ibm.com/internet-of-things
* https://plot.ly/javascript/
* https://console.bluemix.net/docs/services/IoT/index.html#gettingstartedtemplate
* https://www.ibm.com/cloud/cloudant
* https://developer.ibm.com/clouddataservices/cloudant-get-started/

