Updated as of Feb, 5 

This page is for the broad overview of how this program currently works, a more in depth explanation will be made into their own pages.

There are three layers to the code, WPF/XAML, C# and the C++ which correspond to the view, the view model and the model respectively. The WPF communicates with the C# through data binding and control events. The C# communicates to the C++ using PInvoke, and a managed wrapper + object. Finally the C++ communicates with the C# through callbacks.

The one exception to this is updating LiveCharts which currently makes a new chart and then overwrites the old one when it needs to be updated.


A quick walk through of the code to create 1000 players would look like this

1: C#: On load C# passes the appropriate callbacks to C++.
2: WPF: User enters 1000 into the upper left text box and clicks on the "Make Players" button
3: C#: disables the "Make Players" button while the players are being created
4: C#: creates a new thread and calls the PInvoke method "cpp_MakePlayers()" and passes 1000 as a parameter
5: C++: Creates 1000 players with a skill that follows the random distribution and keeps track of where they are placed
6: C++: Finishes and calls the callback to C# to update the player distribution (C++ tells C# that is done)
7: C#: Retrieves the new distribution, places the data into the appropriate area and invokes the OnPropertyChanged events
8: C#: "Make Players" button is re-enabled
8: WPF: Notified that the data has changed updates to reflect the information

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/MainWindow_Text.PNG" width="500" />

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/MainWindow_Chart.PNG" width="500" />