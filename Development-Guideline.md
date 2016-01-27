# Mockup proposal:
![](http://content.screencast.com/users/AlexeiGubanov/folders/Snagit/media/eae16bc8-bb89-4959-98be-10542e97dd94/01.25.2016-12.05.png)

# Implementation points:
1. XLSWorkLogDataProvider – takes xlsx file as input and returns the list of worklogs.
See [input.xls](https://github.com/AlexeiHelmes/h14r.me/blob/master/src/test/resources/xlsx/input.xls) and [output.xls](https://github.com/AlexeiHelmes/h14r.me/blob/master/src/test/resources/xlsx/output.xls)
2. JIRAWorkLogDataProvider – downloads xlsx from a jira and returns the list of worklogs using XLSWorkLogDataProvider 
3. YARGTemplateProcessor – renders target file using a template
4. MainApplication – UI itself

# Technical info
1. Template generation - https://github.com/Haulmont/yarg 

2. Audatex jira communication

**Authentification:**
http request (POST https://jira.audatex.com/jira/login.jsp os_username=... os_password=…)

**XLSX report:**
https://jira.audatex.com/jira/secure/TempoUserBoard!excel.jspa?v=1&periodType=FLEX&periodView=DATES&from=01/Dec/15&to=29/Dec/15