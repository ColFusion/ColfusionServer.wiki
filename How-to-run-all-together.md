## A set of steps to run the whole system

1. Make sure apache server is running.
2. Make sure mysql server is running.
2. Make sure neo4j is running.
3. Start Carte server:
 1. Open terminal/command prompt.
 2. Going to folder where you clone PentahoKettle repo then to kettle-data-integration. 
 3. On Unix based system then run `./carte.sh 127.0.0.1 8081`, on windows `Carte.bat 127.0.0.1 8081`. Don't close the terminal
4. Open Eclipse and start tomcat server by right clicking on the tomcat server in the servers tab and start the server.
5. If you need openrefine:
 1. First you need to build the project by right clicking on the build.xml file in Eclipse Project Explorer and then select Run->Ant Build
 2. In Eclipse Project Explorer find Refine.launch file, right click on it and select run

Open Colfusion in the browser and enjoy.