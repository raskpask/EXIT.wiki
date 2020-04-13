The EXIT system is currently running on a Raspberry PI operating on Raspbian on the KTH network. 
It uses a MariaDB server to host the database.
## How to run the system
This guide assumes that the intended server has node.js, npm, and an SQL based database system installed. 
1. Pull the code from this repository into a directory on the system.
2. (If there is no database) (The application is built using MariaDB, and that's the server that we recommend for this project. The SQL used should be compatible with other mySQL versions.) Start the database software and use the dump.sql file located in the 'tests' directory to create the system database.
3. Build the project using 'npm run build'
4. Start the system using 'sudo npm start'

The system should now be accessible on port 80 on your device. 