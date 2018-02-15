As of 2-14-18

Nothing too notable about the WPF so far other than the multibinding described below. I would like to point out the row and column definitions that should hopefully allow the WPF to easily grow as needed.

<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/WPF_XAML_2-14.PNG" width="1000" /><br />


The multibinding is for the text version of the player distribution. Originally it was supposed to pull from two sources, one for player per division and another for player per tier. As I was implementing it I realized it just made more sense to have everything in one container but I kept the multibinding for practice, just in case and it allowed me to easily format the sections.


<img src="https://raw.githubusercontent.com/RussellGoddard/Matchmaking-Player-Generator/master/Pictures/WPF_XAML_PlayerDistroMulti.PNG" width="1000" /><br />