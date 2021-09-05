# Welcome to the Appointment Info Feature Wiki Page

This feature page will be developed by **Joshua**, and is used to record _Appointment Info_ within the application.

The code will be able to:
* Create new records
* Update existing records
* Delete existing records

**the Front Page **
TextBox x:Name="_EventName" PlaceholderText="Appointment" Header="Description"
TextBox x:Name="_Location" Header="Location" 
CalendarDatePicker x:Name="_EventDate" Header="Event Date" 
TimePicker x:Name="_StartTime" Header="Start Time" 
TimePicker x:Name="_EndTime" Header="End Time" 


### **SQLite Database Columns**
public int AppointmentID [PrimaryKey, AutoIncrement] 
public string EventName = [Unique]
public string Location = [NotNull]
public string EventDate = [NotNull]
public string StartTime = [NotNull]
public string EndTime = [NotNull]

### **Create New Records using the Add Appointment Button **

Process
All Fields need to be Filled in before 
press the Add Appointment Button 
Record will be created in the below ListView Stackpanel

private async void AddAppointments_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                string CDay = _EventDate.Date.Value.Day.ToString();
                string CMonth = _EventDate.Date.Value.Month.ToString();
                string CYear = _EventDate.Date.Value.Year.ToString();
                string FinalDate = "" + CMonth + "/" + CDay + "/" + CYear;

                string StimeHour = _StartTime.Time.Hours.ToString();
                string StimeMin = _StartTime.Time.Minutes.ToString();
                string SFinalTime = "" + StimeHour + ":" + StimeMin;

                string EtimeHour = _EndTime.Time.Hours.ToString();
                string EtimeMin = _EndTime.Time.Minutes.ToString();
                string EFinalTime = "" + EtimeHour + ":" + EtimeMin;

                if (_EventName.Text.ToString() == "")
                {
                    MessageDialog dialog = new MessageDialog("No value entered", "Oops..!");
                    await dialog.ShowAsync();
                }
                else
                {
                
                    conn.CreateTable<Appointments>();
                    conn.Insert(new Appointments
                    {
                        EventName = _EventName.Text.ToString(),
                        Location = _Location.Text.ToString(),
                        EventDate = FinalDate,
                        StartTime = SFinalTime,
                        EndTime = EFinalTime,
                    }) ;
                    // Creating table
                    Results();
                }
            }
            catch (Exception ex)
            {
                if (ex is FormatException)
                {
                    MessageDialog dialog = new MessageDialog("You forgot to enter the Amount or entered an invalid Amount", "Oops..!");
                    await dialog.ShowAsync();
                }
                else if (ex is SQLiteException)
                {
                    MessageDialog dialog = new MessageDialog("Appointment already exist, Try Different Name", "Try Again!");
                    await dialog.ShowAsync();
                }
                else
                {
                    MessageDialog dialog = new MessageDialog("Unknown Error", "Try Again!");
                    await dialog.ShowAsync();
                }
            }
        }

**Create New Records using the Delete Appointment Button **
Process
1 records needs to be selected before 
press the Delete Appointment Button 
private async void DeleteAppointments_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                string AccSelection = ((Appointments)AppointmentsView.SelectedItem).EventName;
                //  string AccSelection = "";
                if (AccSelection == "")
                {
                    MessageDialog dialog = new MessageDialog("No selected Item", "Oops..!");
                    await dialog.ShowAsync();
                }

                else
                {
                    conn.CreateTable<Appointments>();
                    var query1 = conn.Table<Appointments>();
                    var query3 = conn.Query<Appointments>("DELETE FROM Appointments WHERE EventName ='" + AccSelection + "'");
                    AppointmentsView.ItemsSource = query1.ToList();
                }
            }
            catch (Exception ex)
            {
                if (ex is NullReferenceException)
                {
                    MessageDialog dialog = new MessageDialog("No item selected", "Try Again!");
                    await dialog.ShowAsync();
                }
            }
        }

**Create New Records using the Edit Appointment Button **
Process
All Fields need to be Filled in 
1 records needs to be selected
press the Edit  Appointment Button 
 private async void UpdateAppointments_Click(object sender, RoutedEventArgs e)
        {
            try
     
            {
                int Appid = ((Appointments)AppointmentsView.SelectedItem).AppointmentID;

                string CDay = _EventDate.Date.Value.Day.ToString();
                string CMonth = _EventDate.Date.Value.Month.ToString();
                string CYear = _EventDate.Date.Value.Year.ToString();
                string FinalDate = "" + CMonth + "/" + CDay + "/" + CYear;

                string StimeHour = _StartTime.Time.Hours.ToString();
                string StimeMin = _StartTime.Time.Minutes.ToString();
                string SFinalTime = "" + StimeHour + ":" + StimeMin;

                string EtimeHour = _EndTime.Time.Hours.ToString();
                string EtimeMin = _EndTime.Time.Minutes.ToString();
                string EFinalTime = "" + EtimeHour + ":" + EtimeMin;

                if (_EventName.Text.ToString() == "")
                {
                    MessageDialog dialog = new MessageDialog("No value entered", "Try Again..!");
                    await dialog.ShowAsync();
                }
                else
                {

                    // conn.CreateTable<Appointments>();
                     var query1 = conn.Query<Appointments>("UPDATE Appointments set EventName='" + _EventName.Text.ToString() +"' WHERE AppointmentID =" + Appid + "");
                    var query2 = conn.Query<Appointments>("UPDATE Appointments set Location = '" + _Location.Text.ToString() + "' WHERE AppointmentID ='" + Appid + "'");
                    var query3 = conn.Query<Appointments>("UPDATE Appointments set EventDate = '"+ FinalDate + "' WHERE AppointmentID ='" + Appid + "'");
                    var query4 = conn.Query<Appointments>("UPDATE Appointments set StartTime = '" + SFinalTime + "' WHERE AppointmentID ='" + Appid + "'");
                    var query5 = conn.Query<Appointments>("UPDATE Appointments set EndTime = '" + EFinalTime + "' WHERE AppointmentID ='" + Appid + "'");

                    Results();
                }
            }
            catch (Exception ex)
            {
                if (ex is FormatException)
                {
                    MessageDialog dialog = new MessageDialog("You forgot to enter the Amount or entered an invalid Amount", "Try Again..!");
                    await dialog.ShowAsync();
                }
                else if (ex is SQLiteException)
                {
                    MessageDialog dialog = new MessageDialog("Appointment already exist, Try Different Name", "Try Again!");
                    await dialog.ShowAsync();
                }
                else if (ex is NullReferenceException)
                {
                    MessageDialog dialog = new MessageDialog("Event Name must be unique, Try Different Name", "Try Again!");
                    await dialog.ShowAsync();
                }
                else
                {
                    MessageDialog dialog = new MessageDialog("Unknown Error", "Try Again!");
                    await dialog.ShowAsync();
                }
            }
        }