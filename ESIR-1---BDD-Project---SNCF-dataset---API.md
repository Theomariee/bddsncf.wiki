# ESIR1 Project on SNCF's API
The goal is to analyse data coming from the API by creating a database filled by an algorithm


## Session summary

08/02/2018 : 
Discovered project. VM creation on the ISTIC network. Research on the API and communications test with the VM.
Took notes on a Google Drive. Created a Trello to manage tasks to do.

TO DO on the 02/12/2018 : Get our first data with the API. Debate about which database to use and why.

***

02/12/2018 : First script.sh version. Outputs a .json file that contains the result returned by the API where asked about an elementary request (found in the documentation). Filled the trello. Set Git up and comitted first files. We chose to use relational databases for the project in order to use joints. Argued about which main language to use for our future scripts.

TO DO on the 02/19/2018 : Set the DB model we need and determine the data to use from SNCF dataset.

***

02/19/2018 :  created a JSON file with every SNCF station in France for travelers.
Understanding the API and how to query it.

TO DO on the 02/**/2018 : create the script to query the DB every X second(s) and put the results in a JSON file

***

02/27/2018 : created PostGreSQL DB on the VM. Injecting JSON formated data will be done thanks to the compatibility given by PostGreSQL.