The EXIT system is currently running on a Raspberry PI operating on Raspbian on the KTH network. 

## How to run the system
This guide assumes that the intended server has node.js, npm, and an SQL based database system installed. 
1. Pull the code from this repository into a directory on the system.
2. (If there is no database) Start the database software and run the EXIT_MODEL_SQL.sql file to create the system database.
3. Build the project using 'npm run-build'
4. Start the system using 'npm start'

The system should now be accessible on port 8080 on your device. 