# Welcome to the Personal Info Feature Wiki Page

This feature page was developed by **Kayla**, and is used to record _Personal Information_ within the application.

The code will be able to:
* Create new records
* Update existing records
* Delete existing records

### the Front Page
TextBox x:Name="_firstName" PlaceholderText="First Name" 
TextBox x:Name="_surname" PlaceholderText="Surname" 
DatePicker x:Name="_DOB" Header="Date of Birth"
RadioButton x:Name="Male" GroupName="gender" IsChecked="False"  Content="Male"
RadioButton x:Name="Female" GroupName="gender" IsChecked="False" Content="Female"
RadioButton x:Name="Other" GroupName="gender" IsChecked="False" Content="Other"
TextBox x:Name="_email" PlaceholderText="Email Address"

### SQLite Database Columns
public int PersonalID = [PrimaryKey, AutoIncrement]
public string FirstName = [NotNull]
public string Surname = [NotNull]
public string DOB = [NotNull]
public string Gender 
public string Email = [NotNull]

### Create New Records using the Add Personal Info Button 

Process
All Fields (excl gender) need to be Filled in 
press the Add personal Button 
Record will be created in the below ListView Stackpanel

private async void AddPersonalInfo_Click(object sender, RoutedEventArgs e)
        {
            string Day = _DOB.Date.Day.ToString();
            string Month = _DOB.Date.Month.ToString();
            string Year = _DOB.Date.Year.ToString();
            string ChosenDate = "" + Day + "/" + Month + "/" + Year;

            try
            {
                if (_firstName.Text.ToString() == "" || _surname.Text.ToString() == "")
                {

                }
                else if (_DOB.SelectedDate == null)
                {

                }
                else if (_email.Text.ToString() == "")
                {
                    MessageDialog dialog = new MessageDialog("You must enter all fields", "Oops..!");
                    await dialog.ShowAsync();
                }
                else
                {
                    string gender;
                    if (Male.IsChecked == true)
                    {
                        gender = Male.Content.ToString();
                    }
                    else if (Female.IsChecked == true)
                    {
                        gender = Female.Content.ToString();
                    }
                    else
                    {
                        gender = Other.Content.ToString();
                    }
                    conn.Insert(new Personal()
                    {
                        FirstName = _firstName.Text,
                        Surname = _surname.Text,
                        DOB = ChosenDate,
                        Gender = gender,
                        Email = _email.Text,

                    }); ;
                    Results();
                }
            }

            catch (Exception ex)
            {
                if (ex is FormatException)
                {
                    MessageDialog dialog = new MessageDialog("You forgot to enter the Value or entered an invalid Data", "Oops..!");
                    await dialog.ShowAsync();
                }
                else if (ex is SQLiteException)
                {
                    MessageDialog dialog = new MessageDialog("Personal Info already exist, Try Different Name", "Oops..!");
                    await dialog.ShowAsync();
                }
                else
                {
                    /// no idea
                }
            }
        }

### Create New Records using the Delete Personal Info Button
Process
1 records needs to be selected before 
press the Delete Personal Info Button 

private async void DeletePersonalInfo_Click(object sender, RoutedEventArgs e)
        {
            MessageDialog ShowConf = new MessageDialog("Deleting this Account will delete all transactions of this account", "Important");
            ShowConf.Commands.Add(new UICommand("Yes, Delete")
            {
                Id = 0
            });
            ShowConf.Commands.Add(new UICommand("Cancel")
            {
                Id = 1
            });
            ShowConf.DefaultCommandIndex = 0;
            ShowConf.CancelCommandIndex = 1;

            var result = await ShowConf.ShowAsync();
            if ((int)result.Id == 0)
            {
                try
                {
                    string AccSelection = ((Personal)PersonalInfoView.SelectedItem).FirstName;
                    if (AccSelection == "")
                    {
                        MessageDialog dialog = new MessageDialog("Not selected the Item", "Oops..!");
                        await dialog.ShowAsync();
                    }
                    else
                    {
                        conn.CreateTable<Personal>();
                        var query1 = conn.Table<Personal>();
                        var query3 = conn.Query<Personal>("DELETE FROM Personal WHERE FirstName ='" + AccSelection + "'");
                        PersonalInfoView.ItemsSource = query1.ToList();
                    }
                }
                catch (NullReferenceException)
                {
                    MessageDialog dialog = new MessageDialog("Not selected the Item", "Oops..!");
                    await dialog.ShowAsync();
                }
            }

        }

### Create New Records using the Edit Personal Info Button
Process
Fields need to be Filled in 
1 existing record to then be selected from list to be edited with new info
press the Edit  personal info Button 

private async void EditPersonalInfo_Click(object sender, RoutedEventArgs e)
        {
            string Day = _DOB.Date.Day.ToString();
            string Month = _DOB.Date.Month.ToString();
            string Year = _DOB.Date.Year.ToString();
            string ChosenDate = "" + Day + "/" + Month + "/" + Year;

            string gender;
            if (Male.IsChecked == true)
            {
                gender = Male.Content.ToString();
            }
            else if (Female.IsChecked == true)
            {
                gender = Female.Content.ToString();
            }
            else
            {
                gender = Other.Content.ToString();
            }

            try
            {
                string AccSelection = ((Personal)PersonalInfoView.SelectedItem).FirstName;
                if (AccSelection == "")
                {
                    MessageDialog dialog = new MessageDialog("Please Select which one should be edited", "Oops..!");
                    await dialog.ShowAsync();
                }
                else
                {

                    string FirstName1 = _firstName.Text;
                    string Surname1 = _surname.Text;
                    string DOB1 = ChosenDate;
                    string Gender1 = gender;
                    string Email1 = _email.Text;

                    conn.CreateTable<Personal>();
                    var query = conn.Table<Personal>();
                    var queryEdit = conn.Query<Personal>("UPDATE Personal SET FirstName ='" + FirstName1 + "', Surname ='" + Surname1 + "', DOB ='" + DOB1 + "', Gender ='" + Gender1 + "', Email ='" + Email1 + "' WHERE FirstName ='" + AccSelection + "'");
                    Results();
                }

            }
            catch (NullReferenceException)
            {
                MessageDialog dialog = new MessageDialog("Please select record to edit ", "Error !!");
                await dialog.ShowAsync();

            }
        }