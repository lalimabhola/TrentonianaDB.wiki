# Files Added: what they are and why we have them
(see next header for installation instructions)  

**AFT.csv** : This file holds the values for the Audio File table. This document can make it easy to bulk add new audio files and the corresponding information to the database. Just add your values in the correct format and run `\i CopyCSV.sql` to populate the Audio File table with new tuples! You must be in your psql database the run the command.  
  
**CopyCSV.sql** : this file takes the values from a csv file (AFT.csv n this case) and converts it to values which it enters into the specified database table. You must ensure the path the csv file is correct and you must use a csv file. You may need to change your user permissions to superuser to use some of the functionalities of this file.  

**Stage 3 and 4 Doc Edits** : Minor Edits the the EER diagram and relational schema to show the change of attribute names and adding one attribute to hold a link for the Audio File.  
  
**TerminalLog.txt** : a record of our terminal session of running the `./run.sh` file and the queries held in the queries.sql file. The txt shows that they all run correctly and contain no spurious tuples.  
  
**creates.sql** : this document is used by the run.sh file and contains all the commands to create tables and view for the database.  
  
**drop.sql** : running this file within your psql database will cause all the views and tables from creates.sql to be dropped/deleted. To use run the command `\i drop.sql`  
  
**populate.sql** : this file is used by run.sh to populate all of the tables except for Audio Files which is populated using CopyCSV.sql  
  
**queries.sql** : this file holds all of the queries our group created and the entire file can be run at once using `\i queries.sql` in the psql database, or, you can run the queries one at a time. These queries demonstrate the different sql commands our database is capable of doing.  
  
**run.sh** : this file is the file you run to create, set up and populate the database. You may need to run `chmod +x run.sh` to be able to run this run. Run this file in the regular terminal, not psql. Some of the path variables within run.sh may need to be changed depending on which file you are in when you run it. Please keep this in mind before using.

**run-web.sh** : this file runs the web server using flask. Like run.sh, you may need to run `chmod +x run-web.sh` to be able to run this file. After it's executed, you can access the web site using http://127.0.0.1:5000/ in Firefox or any web browser. Use ctrl + c in the terminal to stop the web server from running.
  
# INSTALLATION INSTRUCTIONS  
Download the contents of our repo. Within the file CAB DOCS is the file Database Documents where you will find the needed files.
With psql installed, run these commands to change your user permissions to super user:  
`sudo -u postgres psql`  
`alter role <your username> superuser`  
This allows you to use COPY in the CopyCSV.sql file.  
In the CopyCSV file, you may need to change the path specified for the FROM command. Also, in the run.sh file, you may need to change the path to each .sql file.  
Once your permissions and paths are set, create your database by typing the following commands  
`chmod +x run.sh`  
`./run.sh`  
This is a script that completes the tasks of creating tables, as well as populating them with data. The script leaves you within the psql database and from there, you are able to begin using psql queries to do whatever you may need to do with the data!  

To run and access the web interface,
install the following packages

`sudo apt update`
`sudo apt install python3-pip`

install psycopg2
`pip3 install psycopg2-binary`

install flask
`pip3 install flask`

logout, then login again to inherit new shell environment

run the following command:
`chmod +x run-web.sh`
`./run-web.sh`
then browse to http://127.0.0.1:5000/

To drop the database. Run the command  
`\i drop.sql`  
in your psql database to drop all the views and tables. Enter  
`\q`  
to exit your database and enter  
`dropdb TrentonianaDB`  
to drop the entire database.