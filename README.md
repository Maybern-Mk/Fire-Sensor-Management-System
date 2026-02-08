🔥 Fire Sensor Maintenance & Network Analytics (SQL Project)
📌 Project Overview

This project analyzes fire sensor maintenance records and network performance logs using SQL Server.
The goal is to identify high-maintenance sensors, technician workload, network reliability issues, and sensor performance metrics to support better operational decision-making.

🎯 Objectives

Identify sensors requiring frequent maintenance

Analyze technician task distribution

Monitor battery health and sensor uptime

Detect locations with frequent network disconnections

Evaluate network performance using latency and packet loss

Understand sensor distribution across locations

🗄️ Database Tables Used
1️⃣ Fire Sensor Maintenance Log

Table: [dbo].[Fire sensor maintainance log]

Key columns:

Sensor_ID

Location

Maintenance_Required

Battery

Technician_Assigned

Uptime_hrs

Status

2️⃣ Fire Sensor Network Logs

Table: [dbo].[Fire sensor Network_Logs]

Key columns:

Sensor_ID

Location

Status

Latency_ms

Packet_loss

Reconnection_Required

📊 SQL Queries & Insights
1️⃣ Sensors with Highest Maintenance Frequency

Identifies sensors and locations requiring frequent maintenance.

SELECT Sensor_ID, Location, COUNT(*) AS Maintenance_Count
FROM [dbo].[Fire sensor maintainance log]
WHERE Maintenance_Required >= 1
GROUP BY Sensor_ID, Location
ORDER BY Maintenance_Count DESC;

2️⃣ Average Battery Health

Calculates overall average battery percentage across all sensors.

SELECT AVG(Battery) AS Average_battery_percentage
FROM [dbo].[Fire sensor maintainance log];

3️⃣ Technician Workload Distribution

Shows how maintenance tasks are distributed among technicians.

SELECT Technician_Assigned, COUNT(*) AS Task_Assigned
FROM [dbo].[Fire sensor maintainance log]
GROUP BY Technician_Assigned
ORDER BY Task_Assigned;

4️⃣ Top 5 Sensors by Uptime

Identifies the most reliable sensors based on uptime.

SELECT TOP 5 Sensor_ID, Uptime_hrs
FROM [dbo].[Fire sensor maintainance log]
ORDER BY Uptime_hrs DESC;

5️⃣ Location with Most Network Disconnections

Finds the location experiencing the highest number of disconnections.

SELECT TOP 1 Location, COUNT(Status) AS Status_count_by_location
FROM [dbo].[Fire sensor Network_Logs]
WHERE Status = 'Disconnected'
GROUP BY Location;

6️⃣ Sensors Requiring Frequent Reconnection

Identifies sensors that frequently require reconnection.

SELECT Sensor_ID, COUNT(Reconnection_Required) AS Sensorwise_Reconnection_Required
FROM [dbo].[Fire sensor Network_Logs]
GROUP BY Sensor_ID;

7️⃣ Sensors with High Latency Under Packet Loss

Finds sensors experiencing high latency when packet loss exceeds acceptable limits.

SELECT TOP 1 Sensor_ID, AVG(Latency_ms) AS Average_Latency
FROM [dbo].[Fire sensor Network_Logs]
WHERE Packet_loss > 5
GROUP BY Sensor_ID;

8️⃣ Sensor Count by Location

Shows how sensors are distributed geographically.

SELECT Location, COUNT(Sensor_ID) AS Number_of_Sensor
FROM [dbo].[Fire sensor maintainance log]
GROUP BY Location;

9️⃣ Technician-Specific Sensor Performance

Evaluates average uptime of sensors maintained by a specific technician.

SELECT Sensor_ID, Technician_Assigned, AVG(Uptime_hrs) AS Average_Uptime
FROM [dbo].[Fire sensor maintainance log]
WHERE Technician_Assigned = 'T003'
GROUP BY Sensor_ID, Technician_Assigned;

🔍 Key Insights

Certain sensors and locations require disproportionately high maintenance

Technician workload is unevenly distributed

Some locations show persistent network instability

High packet loss correlates with increased latency

Sensors maintained by specific technicians show varying uptime performance

🚀 Future Improvements

Add time-based trend analysis (monthly/quarterly)

Integrate visualization dashboards (Power BI / Tableau)

Introduce predictive maintenance using historical patterns

Automate alerts for frequent disconnections or low battery levels

👤 Author

Mrudul Paku
SQL | Data Analytics | Operational Intelligence
