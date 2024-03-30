Document Date: March 27, 2024

Document Author: Alan Wagner

Manage Schedules and their Events for X10 Controllers and X10 Devices/Units/Modules.
- Multiple X10 Controllers can be used simultaneously.
- Easily move X10 Units between X10 Controllers.
- MS Access is the default database.
- Optionally, MS SQL database can be used.

Project developed using:
- X10ManagerDesktop
	- Microsoft Visual Studio Community 2017
	- Microsoft .NET Framework Version 4.8
	- vb.net
- X10Manager (command line)
	- Microsoft .NET Framework Version 4.0.30319
	- vb.net
	- c#.net

======================================================

Specifications:

- Supported X10 Controllers:
	- CP290 X10 Home Control Interface
	- CM11A X10 2-Way Computer Interface
	- CM15A X10 ActiveHome Pro

- Operating System:
	- Microsoft Windows 8, 8.1 or 10 (32 bit or 64 bit)
	- Windows Server 2019 (64 bit)
	
	Notes:

		1)	Microsoft .Net Framework Version 4.x is needed for X10Manager (command line).

		2)	X10 USB ActiveHome (ACPI-compliant) driver is needed for CM15A Controller.
			The driver can be found in compressed zip archive “C:\X10Manager\X10_USBWindows_v6.0.0.210.zip”.
			Usually Windows 8, 8.1 or 10 will plug-n-play the driver as a powered-up CM15A controller
			is connected to a USB port.
			For Windows Server 2019, the driver will have to be installed.

- "Adobe Reader" or "Adobe Acrobat" is needed to read file X10ManagerDesktop_OperationsManual.pdf which contains the "X10ManagerDesktop Operations Manual" document.

  "Adobe Reader" or "Adobe Acrobat" can be found at:

		https://get2.adobe.com/reader/ 

- Computer Interface:
	- For each CP290 Controller: RS-232 Port (600 baud, 8 data bits, no parity, 1 stop bit, no flow control)
	- For each CM11A Controller: RS-232 Port (4800 baud, 8 data bits, no parity, 1 stop bit, no flow control)
	- For each CM15A Controller: USB Port (1.1, 2, 3)

- Notes regarding CM15A USB Interface:
	- USB Interface uses "X10 USB ActiveHome (ACPI-compliant)" driver provided with MS Windows (usually plug-n-play will automatically load the driver).
	- A copy of "X10 USB ActiveHome (ACPI-compliant)" driver is provided with the project. Windows Server 2019, needed the driver installed manually.
	- Programmatically, c#.net CreateFile(), WriteFile() and ReadFile() are used to access the USB interface.
	- USB endpoint 0x81 is data from the controller - read (IN)
	- USB reads from the controller are multiples of 8 bytes.
	- USB endpoint 0x02 is data to the controller - write (OUT)
	- USB write byte count is determined by the CM15A_Function used for the write.

======================================================

1st Time Quick Start:

1) Extract folder "X10ManagerDesktop_Installer" from X10ManagerDesktop_Installer_Release.zip to "C:\X10ManagerDesktop_Installer"
2) "Run as administrator" ImportCert_X10ManagerDesktop_Installer.cmd
3) Install X10ManagerDesktop_Installer.msi

++++++++++++++++++++++++++++++++++++++++++++++++++++++

Quick Start Notes:

	A) If already running an earlier version:
		1) Backup database BEFORE removing earlier version.
		2) After successful instalation of this version, Restore backup made in step A-1.
	
	B) Refer to section "X10ManagerDesktop Operations Manual" - "Remove Installation" - "Preserve Files and X10 database" 
	   regarding steps for database Backup and Restore.
	
======================================================

Notes:

1)	A normal X10ManagerDesktop and X10Manager (command line) installation will create new folders in the following locations:
	- C:\X10ManagerDesktop_Installer
	- C:\Program Files (x86)\trekkerphotoart.com\X10ManagerDesktop_Installer
	- C:\X10Manager
	Note: Existing folders and their contents will be replaced.
	
2)	"C:\Program Files (x86)\trekkerphotoart.com\X10ManagerDesktop_Installer" contains files needed for operation of X10ManagerDesktop.
	- When a Repair or Remove Installation is performed, this folder and its contents are removed.
	- A Repair Installation will re-create this folder and its contents.
	Note: Do not add or modify files in this location.
	
3)	“C:\X10Manager” contains files needed for operation of both X10ManagerDesktop and X10Manager (command line).
	- When a Repair or Remove Installation is performed, this folder, its subfolders and its contents are removed.
	- With a Repair Installation, the core files and some support command scripts (.cmd) are re-created.
	Note: Before a Repair or Remove is performed, review "Preserve Files and X10 database" section in the "X10ManagerDesktop Operations Manual".

4)	Detailed information regarding Installation, Repairing the Installation, Removing the Installation,
	and Preserving Command Script files and X10 Access database can be found in the "X10ManagerDesktop Operations Manual".
	
5)	X10Manager (command line) and the Access Database (X10Db.mdb) used by X10ManagerDesktop and X10Manager (command line) are typically located at "C:\X10Manager".

6)	The Access Database "X10Db.mdb" must be in the same folder with "X10Manager.exe" and its program support files 
	"X10Manager.exe.config, ParadoxReader.dll, X10Include.dll, X10IncludeCM.dll".
	
7)	Detailed information about X10ManagerDesktop and X10Manager (command line) can be found in "X10ManagerDesktop Operations Manual".

8)	Information regarding installation, setup and operation of X10 Controllers and X10 Modules is not covered in "X10ManagerDesktop Operations Manual".

======================================================

Licensing:

Copyright (c) February 2006 trekkerphotoart.com
This entire project (including and not limited to Documentation, Images, Executables, Libraries and Scripts) is Licensed under the "CREATIVE COMMONS PUBLIC LICENSE (CCPL)".
The "CCPL" can be found in "X10ManagerDesktop Operations Manual", "Licensing" section.

======================================================

Credits:

ParadoxReader.DLL (ParadoxReader) contains source code from, "Code Project", "Paradox database native .NET reader" by Petr Bříza, March 17, 2011, v1.2.
Modifications have been added by Alan Wagner that allow ParadoxReader, as used in X10ManagerDesktop and X10Manager, to read X10 Lighthouse Scene BLOB data.
Original ParadoxReader source code is Licensed under: "The Code Project Open License (CPOL) 1.02"
The "CPOL" can be found in "X10ManagerDesktop Operations Manual", "Appendix", "The Code Project Open License (CPOL) 1.02" section.

======================================================

Release notes:

X10ManagerDesktop
X10Manager (Command Line)

	Current release fixes/enhancements:
		- For the CM15A Controller, fixed issue causing controller to transmit "0x5c" (plus two additional bytes) every minute.
		- Added constant CM15A_AcknowledgeMalformedTimerOrMacroEvent = 0x5c
		
		  Notes regarding the "0x5c" code:
			dataBuffer: 0x5c 0x01 0xa8
			The two bytes of data after 0x5c code:
			- 1st byte after 0x5c is the number of data bytes to follow.
			- 2nd_byte_after_0x5c...to_last_byte based on byte count are the data bytes associated to the 0x5c code.
				0xa8 --> Memory location value for "------------- timer initiators END ------------" does not have a value of 0x0.

			The 0x5c code will be transmitted by the X10 CM15A Controller approximately every minute until resolved.
			
			To help resolve this use "X10ManagerDeskop".
			Select "Controller" - "Edit" and choose the CM15A controller transmitting the 0x5c code.
			Then select "Export Controller Memory to File" for current map of CM15 controller's memory
			in human readable format saved to a text file.

	Prior releases fixes/enhancements:
		- Various fixes and enhancements to method TrekkerPhotoArt.X10IncludeCM.X10CM15AMethods.getDuskDawnDSToffset()
		  for Daylight Savings Time (DST) issues with CM15A Dusk/Dawn table.
		  Here are some program notes:
			// objSetX10TimeClass.lpOutputBuffer[7] = 0x00 or 0x04
			// This is used for Dusk/Dawn DST offset.
			// 0x00 = No DST Offset will be applied to Dusk/Dawn table by Controller.
			// 0x04 = DST Offset (plus 1 hour to what's defined for each Dusk/Dawn table entry) will be applied to Dusk/Dawn table
			// by Controller.
			// This is a "manual" operation:
			//    When 0x00, Dusk/Dawn values are used as defined.
			//    When 0x04, A plus 1 hour offset is added to what's defined for each Dusk/Dawn table entry.
	
		  Notes regarding "manual" operation:
			A "setX10Time" job needs to be scheduled to run every four hours for each controller using Windows "Task Scheduler".
			Example command files for this can be found in "C:\X10Manager\Examples":
				X10Manager_setX10Time_CM11A_HouseLightingCM11A.cmd
				X10Manager_setX10Time_CM15A_HouseLightingCM15A.cmd
				X10Manager_setX10Time_CP290_HouseLightingCP290.cmd
			
			A job needs to be scheduled to run weekly using the "X10Manager_downloadEventsToActiveControllers.cmd" command file.
			Depending on your time zone and if Daylight Savings is observed in your time zone,
			the job needs to be weekly scheduled to run an hour after the yearly Daylight-Time change occurs.
			Otherwise, if your time zone does not observe Daylight Savings, 
			then schedule to run weekly at any time of the day/night that works best for your setup.
		
		- MS Visual Studio 2017
		- Add support for CM11A X10 2-Way Computer Interface
		- TrekkerPhotoArt.X10IncludeCM.X10CM15AMethods.getX10Memory()
		  Only check CM15A_Acknowledgexxxxxxxxx conditions if NumberOfBytesRead<>NumberofBytesToRead
		- Improved Error reporting.
		- Various fixes and enhancements to method TrekkerPhotoArt.X10IncludeCM.X10CM15AMethods.fillX10DuskDawn()
		  for Daylight Savings Time (DST) issues with CM15A Dusk/Dawn table.
		- Added command:
		  "getX10dbEventsOrMacrosWithTodaysStartDateOrStopDate" that checks if a Start Date or Stop Date is on Todays Date.
		  If Start Date(s) or Stop Date(s) are found, then "downloadEventsToActiveControllers" is performed.
		- Addition of X10ManagerDesktop.exe.manifest to allow support for DPI Aware.
		  This allows support for high-dpi (UHD/4K) displays.
		- Removed dependency for ParadoxReader.dll

Default database is MS Access.
Optionally, MS SQL Server can be used in place of MS Access database.
To use MS SQL Server, two config files need their database connection strings modified.
First is for X10Manager and the second is for X10ManagerDesktop.

"C:\X10Manager\X10Manager.exe.config"
	
Change (MS Access):
	
		<add name="X10Db"
			connectionString="Provider=Microsoft.Jet.OLEDB.4.0;Data Source=C:\X10Manager\X10Db.mdb;"
			providerName="System.Data.OleDb"
		/>
	
To (MS SQL Server):
	
		<add name="X10Db"
			connectionString="server=127.0.0.1;uid=X10DbRW;pwd=password;database=X10Db;connect timeout=30;Min Pool Size=20"
			providerName="System.Data.SqlClient"
		/>

"C:\Program Files (x86)\trekkerphotoart.com\X10ManagerDesktop_Installer\X10ManagerDesktop.exe.config"
	
Change (MS Access):
	
		<connectionStrings>
			<add name="TrekkerPhotoArt.My.MySettings.X10DbConnectionString"
			connectionString="Provider=Microsoft.Jet.OLEDB.4.0;Data Source=D:\X10Manager\X10Db.mdb"
			providerName="System.Data.OleDb" />
		</connectionStrings>
	
To (MS SQL Server):
	
		<connectionStrings>
			<add name="TrekkerPhotoArt.My.MySettings.X10DbConnectionString"
			connectionString="Data Source=127.0.0.1;Initial Catalog=X10Db;Persist Security Info=True;User ID=X10DbRW;Password=password;connect timeout=30;Min Pool Size=20"
			providerName="System.Data.SqlClient" />
		</connectionStrings>

The "C:\X10Manager\Examples\X10Manager_createX10DbTables.cmd" command file can be used to create the table schema
after a database is created in the MS SQL Server and the above connection strings are modified.

If already using MS Access and want to change over to MS SQL Server:

	1) Backup database BEFORE changing connection strings.
	2) Restore database AFTER changing connection strings and running "X10Manager_createX10DbTables.cmd".
