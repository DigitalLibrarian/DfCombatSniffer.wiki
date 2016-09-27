The combat-sniffer script gets all of its data from the eventful interface described in the df hack lua api.  That system actively polls for information, and as a result it cannot get all fine grained data. 

This manifests itself as missing, duplicated, or out of order unit attacks and report events. 

For this reason, the analyzer app highlights the report log text red if it looks like the text went with missing data.  Because of this feature, the analyzer doubles as a way to analyze the accuracy of the eventful system.

At the time of initial dev, testing shows that eventful was missing data about 1-5% of the unit attack data on the development machine.  