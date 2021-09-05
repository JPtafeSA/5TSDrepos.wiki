# Welcome to the Appointment Info Feature Wiki Page

This feature page will be developed by **Joshua**, and is used to record _Appointment Info_ within the application.

The code will be able to:
* Create new records
* Update existing records
* Delete existing records

the Front Page 
TextBox x:Name="_EventName" PlaceholderText="Appointment" Header="Description"
TextBox x:Name="_Location" Header="Location" 
CalendarDatePicker x:Name="_EventDate" Header="Event Date" 
TimePicker x:Name="_StartTime" Header="Start Time" 
TimePicker x:Name="_EndTime" Header="End Time" 


SQLite Database Columns
public int AppointmentID [PrimaryKey, AutoIncrement] 
public string EventName = [Unique]
public string Location = [NotNull]
public string EventDate = [NotNull]
public string StartTime = [NotNull]
public string EndTime = [NotNull]

Create New Records using the Add Appointment Button 
Process
All Fields need to be Filled in before 
press the Add Appointment Button 

Create New Records using the Delete Appointment Button 
Process
1 records needs to be selected before 
press the Delete Appointment Button 

Create New Records using the Edit Appointment Button 
Process
All Fields need to be Filled in 
1 records needs to be selected
press the Edit  Appointment Button 
