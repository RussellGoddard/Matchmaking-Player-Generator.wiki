As of 2-14-18

For the overview, I will walk through how the C# takes the command to create a new player. At the bottom will be the whole C# code in screenshots until an individual section is written for them.

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_Col0.PNG" width="1000" /><br />

After the user clicks the Make Players button is disabled until the method is over to prevent them from spamming creation while one is still ongoing. If the input successfully converts to type int then an asynchronous call is made to MakePlayers(). One note is that there is currently no limit to the number a user can enter, the limit is merely the computer the user has and whether or not they have the patience to wait while they are all made.

MakePlayers() is a simple method it creates a thread to create the players requested and then immediately joins that thread so that it won't return until after it is finished. This allows the Make Players button to remain disabled until after everything is created while freeing up the UI thread for other tasks.

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_PInvoke_C%23Wrapper.PNG" width="1000" /><br />

The ManagedObject class is the only way to access the ManagedWrapper that calls the C++ functions. cw_GetMakePlayer() is a one line method that calls cpp_MakePlayer and passes the input as the argument.

Here is where the C++ takes over and will be covered in the C++ section.

Once the C++ is done it performs a callback on the PlayerDistribution.UpdateDistro() method to tell C# to update the data.

<img src="https://github.com/RussellGoddard/Matchmaking-Player-Generator/blob/master/Pictures/C%23_PlayerDistro_UpdateDistro.PNG" width="1000" /><br />

First the data is marshaled by the ManagedObject to be a 35 element int array. Then the data is played in the proper container, the strings for the text representation are constructed and finally the OnPropertyChanged event is called for each of the updated containers to tell WPF to update.   


--All C# screenshots--

Section that interacts with the WPF

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_OnLoad.PNG" width="1000" /><br />
<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_Col0.PNG" width="1000" /><br />
<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_Col1.PNG" width="1000" /><br />
<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_ViewModel.PNG" width="1000" /><br />

Section that interacts with the C++  

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_PInvoke_C%23Wrapper.PNG" width="1000" /><br />
<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/C%23_PInvoke_Object.PNG" width="1000" /><br />

Section that holds the player distribution info

<img src="https://github.com/RussellGoddard/Matchmaking-Player-Generator/blob/master/Pictures/C%23_PlayerDistro1.PNG" width="1000" /><br />
<img src="https://github.com/RussellGoddard/Matchmaking-Player-Generator/blob/master/Pictures/C%23_PlayerDistro2.PNG" width="1000" /><br />
<img src="https://github.com/RussellGoddard/Matchmaking-Player-Generator/blob/master/Pictures/C%23_PlayerDistro_UpdateDistro.PNG" width="1000" /><br />


