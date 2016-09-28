Once you have the combat-sniffer.lua script installed in %DF%/hack/scripts/, using the tool involves first recording data, and then opening it in the viewer application.

The first step is to design an area battle that you would like.  I suggest you pause the game prior to creating any creatures or anything, so you have a chance to run the sniffer.  The sniffer creates "sessions", which are just handy groupings.  It is helpful to create a separate session for each battle that you are studying.

If you run 'combat-sniffer' in the df hack window it will show the usage : 

>        combat-sniffer -start                           start an unnamed session
>        combat-sniffer -start "<name of session>"       start a named session

Feel free to create any many sessions as you like.  To start a new session during an existing one, just run the -start command again.

Once you have collected all the data you would like to analyze, you can launch the DfCombatSnifferReaderApp.exe

Click File -> Open and navigate to your %DF% directory.  Open "combat-sniffer-log.txt".  

It might take a few seconds, but the ui should load the data and you can view it to your heart's content.

Note, after opening a file, the program will remember the filename.  You can hit F5 to refresh, effectively paging in the data from live arena matches, as you like.

Also please note, that when running the sniffer, you should expect some extra lag as it sniffs out data and writes it to disk.  This isn't a thing that you wanna leave running all the time.

If you encounter any errors, please email your combat-sniffer-log.txt to adam.s.corum@gmail.com along with the exception message.

