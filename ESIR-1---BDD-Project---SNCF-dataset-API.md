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

TO DO on the 02/27/2018 : create the script to query the DB every X second(s) and put the results in a JSON file

***

02/27/2018 : created PostGreSQL SNCF DB on the VM. Injecting JSON formated data will be done thanks to the compatibility given by PostGreSQL. Chose to work on delays. We can ask the API about data from 21 days ago (maximum). Strategy is to ask about the 21 last days on the whole SNCF network (3000+ train stations). 

TO DO on the 03/27/2018 : based on the file that contains all the train stations in France, extract all the UIC (ids) into one single array/file. Use this array to make a script containing 2 nested for loops that asks the API about the departures and arrivals and generates one JSON file per day. How can we input a json file into a PostGreSQL DB ?
Analysis of the structure of the JSON file in order to make a parsing algorithm.

***

03/27/2018 : Achieved our first connection to the PostGreSQL through Python-psycobg2. 

TO DO on the ....... : Set the SNCF DB schema according to the json file that gathers all the train stations. Manually insert one train station to test communication with the Python script which by then calls the API.

***

