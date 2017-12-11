
***
# Description

It is a Windows service that monitors the Delivery folder and detects new deliveries. When a new delivery is tracked, a trigger file is generated in a defined location.

# In what situation should you install this extension?

This is useful when implementing an AIP automation, and the analysis trigger event has to be the delivery of a new version through DMT/AICPortal. Baseline versions are always ignored.

# Installation and Usage

1) Copy the "Application" folder on a server that must have access to the Delivery folder, through local or network share. For possible performance issues, it is recommended to install the service on the server where the Delivery folder is located. In any case, the folder has to be cleared for system accounts access for reading.

2) To install the Windows service, simply run installService-admin.bat. The service will then run as a local system account.
This will not start the service automatically, service must be managed for start and stop. Running uninstallService-admin.bat the service will be uninstalled.

NOTE: Service must be stopped and then uninstelled before any possible extension update, and then re-installed 

3) Service is managed through CDTServiceManager.exe application, through a tray icon menu.

# Features

Application is self-documented accessing the helpFile.htm, which is located in the extension's application folder.

# How it works

Please read helpFile.htm.

# How to contribute

For bugs, feature requests
* create a ticket [here](https://github.com/CAST-Extend/com.castsoftware.uc.castdeliverytrigger/issues)
* for bugs provide:

    * application Level log (located in Log folder)

For contributions
* create a pull request [here](https://github.com/CAST-Extend/com.castsoftware.uc.castdeliverytrigger/pulls)
* contact s.castelluccio@castsoftware.com.

You may also send a thank you if you find this useful.

# CAST AIP Compatibility

From 7.3.0 on.

# Supported DBMS servers

Any.

# Changelog

1.0.0

* First release, no configuration menu

1.1.0

* Added configuration menu
* Added online help
* Added JSON format for trigger

1.1.1

* Corrected JSON output
* Corrected first scan strategy
* Implemented numbering of trigger with same timestamp

# Todos

* Improve logging for first scan operations

# Problems
None as far as now.

# Disclaimer
The extension is delivered as-is.
extension is published under GNU LGPL v3 open source license.

