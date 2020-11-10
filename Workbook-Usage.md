# Summary

Use this report to analyse the all the different tables and Latency in your workspace and agents, show costs and areas for optimisation. 
This report checks the overall workspace Usage.


# Workbook Tabs, explained:
- - -

## Workspace Info
_Placeholder_

## Latency

_Placeholder_

## Cost Analysis

### Workspace
Do you know which Computers or Tables are sending the most data, maybe you have some EventIDs to look at, what would happen if you resolved some of these issues?

On the left in the screenshot you see the Top resources sending data into the Workspace, the Table its going to and the trend over the selected Time Period (60days in the example). Is the resource setup correctly, do you have a tuning opportunity?
This is a good check to see if perhaps one Server is sending more data that another similar one, or maybe you have too much traffic from one country compared to another?

On the right of the screenshot there are the Top EventIDs. This I am often told is a very helpful insight. Maybe if you resolved the "4624" you could save 20GiB of ingestion? In fact, in this case, I'm looking at the past 60days, at 30days, the number drops to 3.3GiB - so something good has happened in the past 30days to reduce this!

![](https://media-exp1.licdn.com/dms/image/C4D22AQH3H_FqoigYmw/feedshare-shrink_800-alternative/0?e=1607558400&v=beta&t=htZxE45PmC51-5cB3AVP-FaZoiXERas4oOEwsLTYY8I)

I show two more views here (see screenshot); in the first you see a Table and Computer view + the EventID (if applicable).

The "GiB used by Computers" view, lets you see details 'per computer' showing how much data a computer is sending, both Billable or Free data.

![](https://media-exp1.licdn.com/dms/image/C4D22AQFDEwT0U-5v9w/feedshare-shrink_800-alternative/0?e=1607558400&v=beta&t=CpwZ6M5fT6LGFDz1Pyvmgrw0n9T_tpSPqUSALzK6zUE)

### Azure Security Center
I look at two parts of Azure Security Center, which can also use a Log Analytics Workspace.
https://lnkd.in/diwruYx

The licence includes "Included data - 500 MB/day" so its important to work out what you have used or are using. I show this in two places on the Cost Analysis tab.

Average GiB per day

The first report, lists the average GiB per today for your workspace, then how much has been sent by the attached Computers monitored by Azure Defender.
In my example 7 computers have sent 0.2GiB, but could have sent 3.6GB before overage.

ASC, Usage Reports

These next two reports break the summary above down in two useful ways, the first bar chart showing the Top 10 consuming Computers. Then an extra bar chart that shows how much *every* Server has sent per day vs. what they are allowed to send as part of the allocation (500MB * <total count of Servers>).
![](https://media-exp1.licdn.com/dms/image/C4D22AQGCNgJsTgd1ig/feedshare-shrink_1280-alternative/0?e=1607558400&v=beta&t=eCKdkulRSpCpEfO1qq7Y1J_rwe2md0O6hJshQVdev8o)

## Azure Sentinel

_Placeholder_

## Regular Checks 

_Placeholder_