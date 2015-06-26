## A set of steps to setup local development environment

1. Install java 8 and you favorite java IDE (we use Eclipse mostly. If you also get Eclipse, make sure it is Eclipse Java EE IDE for Web Developers). You might also need to instal Maven separately on you machine.
2. Install Tomcat 8.
3. Clone code to your local machine. Make sure on your local machine you checkout develop branch.
4. Import project as Existing Maven Project into your IDE.
5. Add Tomcat 8 as a server. For that on the servers tab (view) click on add server and select Tomcat 8 and the location where you put the server on your local machine. 
6. Add colfusionwar to the Tomcat server. Right click on the server in the servers tab and select Add and Remove... and move colfusionserverwar from Available to Configured. Expand the node and see that it has four child nodes.
7. In the Project Explorer, expand the Servers node and then its child. Double click to edit server.xml file. Scroll all the way down and remove "##${maven.build.timestamp}" from the path attribute of the context tag.
8. In the colfusionserverutils project, go to the main/resources and create config.properties file and redefine those properties from config_default.properties file values of which need to be different on your machine.
9. Do the same as in step 8, but in test/resources folder now (note that the file that you need to create should be named config_test.properties).
10. Download Pentaho code from https://github.com/ColFusion/PentahoKettle to any place on you machine.
11. If you need data edit functionality on your local machine, then clone https://github.com/ColFusion/ColfusionOpenRefine project to your local machine and put it next to ColfusionServer root folder. Then import it as existing project into IDE.

Now you should ready to run the code, see how to do it [here](How to run all code)