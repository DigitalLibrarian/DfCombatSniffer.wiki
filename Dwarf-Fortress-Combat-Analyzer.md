Welcome to the Dwarf Fortress combat analyzer.  This repository is for a tool that helps the user record combat data from arena mode, and then analyze that data in detail at a later time.

The solution consists of 
 
* combat-sniffer.lua that you install in your %DF%/hack/scripts/ directory
* an external .net tool to analyze data collected by the sniffer

The first step is to design an area battle that you would like.  I suggest you pause the game prior to creating any creatures or anything, so you have a chance to run the sniffer.  The sniffer creates "sessions", which are just handy groupings.  It is helpful to create a separate session for each battle that you are studying.

If you run 'combat-sniffer' in the df hack window it will show the usage : 

>        combat-sniffer -start                           start an unnamed session
>        combat-sniffer -start "<name of session>"       start a named session

Feel free to create any many sessions as you like.  To start a new session during an existing one, just run the -start command again.

Once you have collected all the data you would like to analyze, you can launch the DfCombatSnifferReaderApp.exe

Click File -> Open and navigate to your %DF% directory.  Open "combat-sniffer-log.txt".  
