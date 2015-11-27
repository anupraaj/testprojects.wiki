App having 1 Activity

Data => Fetch list of countries from: http://staging.pstakecare.com/mock/countries.json

Display them in a list. With headers "name" and  "area". Sort by area.
Store/Cache the list to make it available without internet
The list should be available even after app restart.

The Activity should have two fragments,
Fragment1 : Displaying the list
Fragment2: TextView showing the time and date of the last time API was fetched successfully. And a Refresh button to force download data again.

Fragment2 should be positioned above Fragment1 in portrait mode and to the left of Fragment1 in landscape/tablet mode.

Fetch data everytime activity is launched or refresh button is pressed. In case data cannot be fetched, show error in form of toast and show the stores/cached data fetched before if available.


Use Retrofit(http://square.github.io/retrofit/) to fetch data if possible.