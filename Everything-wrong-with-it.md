All of these take place in TimesViewController:

`https://github.com/robsurrette/Patco-Schedule-3.1/blob/master/PatcoSchedule/TimesViewController.swift`

- TimesViewController is too large.  I basically put everything into the main function.  There should be multiple classes with multiple functions that handle network calls (to check special schedules), getting the selected stations, populating the arrays with the correct times, and then returning it to the UI.

- It does not use Apple's suggested MVC architecture pattern.  in the Model-View-Controller architecture, you should have a View that the user interacts with (the buttons, the station selectors, the table, etc), a Model that just stores data (the times and selected stations), and then finally a controller that is the "brains" of the app that will pull data from the Model, alter it to a presentable state, and then update the View so the users sees the requested data when they choose a start and end station.  In my app, I have a View (the storyboard) and then my ViewController basically acts as the Model and the Controller.  This is incorrect and has led to a joke in the iOS dev world that MVC stands for "Massive View Controller" which is what I have done.

- Instead of using an API to supply which days a special schedule is in effect for, I use a web scraper hack on line 648: `checkSpecialSchedule()`  I download the entire contents of the HTML page of the Patco website that holds the special schedule.  I then scrape this giant string to see if any occurrences of the date come up.  If it does, I know there is a special schedule.

- The main thread in iOS applications should only be used for UI updates, such as changing text when a user makes a selection, or changing the button color when it is pressed.  By not doing my web scraper hack mentioned above on a separate thread, the entire UI will be unusable for 5-10 seconds while the app is downloading the entire web page contents and scraping it for a date.  I should have used a background thread like this:

`DispatchQueue.global(qos: .background).async {`
    `checkSpecialschedule()`
`}`

- The function `stationDirection()` on line 767 is useless.  I was using a switch statement to assign a number (0-12) for the 13 stations.  However, on line 68 I already have an array of stations in order so I could just have used the index value from the array instead of writing a switch statement

- This one is iffy but in terms of User Defaults it is wrong.  User Defaults (line 143) are how you persist data each time the user opens the app.  I'm using it there to save whatever station the user selects so even if they quit and reopen the app their last selected stations will still be there.  I named the keys for the start station and end station `startStationUD` and `endStationUD`.  The `UD` ending there is unnecessary since the type is a User Default.  That would be like calling a string that holds my last name `lastNameString` 

- On line 600 is a tableView that displays the list of times for the user. Each table view cell contains the start and end time as well as the time until that train departs.  Instead of setting up a table view cell properly with a main text label for the times and a subtext label for the departure time, I use the default cell and apply certain text formattings to a range. I should have had "12:45 -> 1:15" as one string and then applied formatting to that, and then applyied a separate format to "Departes in 30 min".  I however had one string, "12:45 -> 1:15 Departes in 30 min" and then counted the number of spaces until the D in Departes and only applied formatting up until that point.

- Also a lot of the spacing and indentation is off lol.  I would use one line break between some lines and like 4 line breaks between others.