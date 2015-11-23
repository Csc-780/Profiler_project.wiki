# 9/17/2015
## Week 1
* Decided on app idea.
* Looked for APIs to be used for the app and read documentation. 
* Looked for similar apps on Play Store to see other features that can be implemented.
* Created repository Profiler_project on Github.
* Created design document with user stories and UI mockups and committed to GitHub.
* Learnt git commands.

### Issues faced
* Unsure of what APIs would be required to implement all features.
* Tools to be used to create design document.

# 9/24/2015
## Week 2
* Created project Profiler_project on android studio and committed to GitHub.
* Created initial setup for the app with MainActivity.
* Added splash screen.
* Designed logo for the app and updated.
* Reading documentation for ListView, ImageButton and ActionBarActivity.

### Issues faced
* Committing, pulling from and pushing to Github from Android Studio.
* We found it much easier to do this from the Terminal.

# 10/1/2015
## Week 3
* Read documentation for Recycler view, FAB, Google maps API.
* Added Recycler View, Card view, FAB.
* Added activity for trigger selection - Location, Time, Battery.
* Added Map activity for location.
* Added time pickers for Time trigger activity.

### Issues faced
* Deprecated APIs.
* Sharing Google map's API key.
* Creating custom FAB.

# 10/8/2015
## Week 4
* Changed the display of the main activity.
* Changed look of FAB.
* Read documentation for Animator, AnimatorSet, ViewTreeObserver, ObjectAnimator.
* Added animation to FAB to expand into three more sub FABs.
* Added animation for FAB collapse.
* Read documentation for Toolbar.

### Issues faced
* Animator effects.
* App Theme issues(SDK compatibility).
* Expand and collapsing the FAB.

### To-do Next Week
* Integrating toolbar.
* Animations for on touch FABs.
* Integrating trigger Functionalities.

# 10/15/2015
## Week 5
* Added draggable marker to display Location on click.
* Added Snack bar to show current location.
* Changed the appearance of time pickers.
* Added seekBar to allow user to set the preferred battery remaining.

### Issues faced
* Sharing the google maps API key.
* Changing ActionBar to toolbar.


# 10/22/2015
## Week 6
* Added Dialog on button click to display preferences in grid view.
* Changing state of images in grid view on click.
* Changed the styling of Action bar.

### Issues faced
* Toolbar rendering problems.
* Reverse geocoding in maps.
 

# 10/29/2015
## Week 7
* Tried to create database with content providers.
* Added a screen to select type of location.

### Issues faced
* Database did not work. We realized that content provider is not needed as we weren't transferring data between applications.

# 11/5/2015
## Week 8
* Changed the view of images in gridview.
* Resetup database using SQLite Helper.
* Added SearchBar for map.

### Issues faced
* Search bar didn't show up on activity bar.
* Changed the map activity to extend AppCompatActivity instead of FragmentActivity.

# 11/12/2015
## Week 9
* Added search functionality to map.
* Search functionality takes input from searchbar and passes it as a query.
* The query is passed using JSONParser to get location details.
* Marker is placed at the location being searched for.

### Issues faced
* Conflicts between updates as we were working on same files.
* Understanding how JSON Parsing works.
* Linking the maps to save locations to Database.

# 11/19/2015
## Week 10
* Added Profile for time trigger.
* Default settings for time trigger will be activated upon selection of time from time pickers(similar to night mode in android apps)
* Added functionality to activate settings/profile at selected battery percentage.(similar to power saver mode)

### Issues faced
* Working with Broadcast Receivers.
* Type casting between output from time pickers to input for alarm Manager.
* Working way around Alarm Manager to not drain excess battery.
