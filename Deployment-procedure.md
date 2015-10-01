# Build the WAR

The first step is to build the validation and to publish it in the maven repository shared with the webapp dependencies.

	host $ vagrant up
	host $ vagrant ssh validation
	guest $ cd /vagrant/vagrant-ressources
	guest $ bash build_validation.sh
	guest $ exit

Then, you need to build the webapp :

	host $ vagrant ssh webapp
	guest $ cd /vagrant/vagrant-ressources
	guest $ bash build_webapp.sh
	
# Deploy on a server 

This script publish the WAR on the local tomcat server, if you want to access the application open a browser and go to [http://192.168.0.101:8080/hit-base-tool](http://192.168.0.101:8080/hit-base-tool). To publish the WAR to another server, the WAR is available at this path : 

	vagrant-erx/project/webapp/hit-erx-tool/hit-base-web/target/hit-base-tool.war
