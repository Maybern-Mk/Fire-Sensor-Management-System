# Fire Sensor Maintenance & Network Analytics (SQL Project)

## Overview  
This project analyzes fire sensor maintenance records and network performance logs using SQL Server to evaluate system reliability and operational efficiency.  

The analysis focuses on identifying high-maintenance sensors, assessing technician workload distribution, and detecting network performance issues to support data-driven decision-making in monitoring systems.

---

## Objectives  
- Identify sensors requiring frequent maintenance  
- Analyze technician workload distribution  
- Monitor battery health and sensor uptime  
- Detect locations with frequent network disconnections  
- Evaluate network performance using latency and packet loss  
- Understand sensor distribution across locations  

---

## Tools and Technologies  
- **SQL Server**  
- **T-SQL** for data querying and analysis  

---

## Dataset Description  

### Fire Sensor Maintenance Log  
- Sensor_ID  
- Location  
- Maintenance_Required  
- Battery  
- Technician_Assigned  
- Uptime_hrs  
- Status  

### Fire Sensor Network Logs  
- Sensor_ID  
- Location  
- Status  
- Latency_ms  
- Packet_loss  
- Reconnection_Required  

---

## Analysis Performed  
- Aggregated maintenance records to identify high-maintenance sensors and locations  
- Evaluated technician workload using task distribution analysis  
- Assessed battery health and uptime to measure sensor reliability  
- Analyzed network logs to detect frequent disconnections  
- Examined latency and packet loss to evaluate network performance  
- Studied sensor distribution across different locations  

---

## Key Insights  
- Certain sensors and locations require disproportionately high maintenance  
- Technician workload is unevenly distributed  
- Some locations exhibit persistent network instability  
- High packet loss is associated with increased latency  
- Sensor performance varies depending on technician handling  

---

## Business Value  
- Improves maintenance planning and resource allocation  
- Enhances network reliability monitoring  
- Supports better technician workload management  
- Enables proactive identification of system failures  
- Assists in optimizing operational efficiency  

---

## Use Case  
This analysis can be applied in smart city infrastructure, industrial IoT systems, and safety monitoring networks to improve reliability, reduce downtime, and optimize maintenance operations.

---

## Future Improvements  
- Add time-based trend analysis (monthly or quarterly)  
- Integrate visualization dashboards using Power BI or Tableau  
- Implement predictive maintenance using historical data  
- Automate alerts for frequent disconnections or low battery levels  

---

## Author  
**Mrudul Paku**  
SQL | Data Analytics | Operational Intelligence  
