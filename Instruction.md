#Native XML databases

##eXist-db
###Overview
* Open source software project for NoSQL databases built on XML technology.
* Current version: eXist 2.2

###Install Guide:  
Follow to http://exist-db.org/exist/apps/doc/quickstart.xml  

1. Download:  
  * Official: https://bintray.com/existdb/releases/exist/2.2/view  
2. Installation:  
  1. Run jar: `java -jar eXist-setup-[version]-revXXXXX.jar`  
  2. Follow installation steps:
    1. Choose the Installation Directory  
    2. Choose the Data Directory  
    3. Choose the Admin Password  
    4. Select the Packs To Install    
    5. Installing Files    
    6. Processing  
    7. (Windows and Linux only) Start Menu and/or Desktop Shortcut Options  
3. Launch:  
  * via menu  
  * `java -jar [install path]/bin/start.jar`  
4. Find: http://localhost:8080/exist/



##MarkLogic Developer
###Overview
* Free, full-featured version of MarkLogic that allows developers to build MarkLogic-based applications with up to 1 TB of data.  
* Current version: Marklogic Server 8.0 2015

###Install Guide
Official guide: https://docs.marklogic.com/guide/installation/procedures#id_28962  
  
1. Download:
 1. Official way:  
    1. Registration(required) (if u wanna download by himself): http://developer.marklogic.com/people/signup  
    2. Official download link (all version): https://developer.marklogic.com/products
 2. Non-official way (exp 01.02.2017):  
    1. Mega download (.rpm unconverted):
    2. Mega download (.rpm to .deb converted): 
2. Installation:  
  1. Step 0 (*only official way*)  
    1. help link: http://stackoverflow.com/questions/30947478/how-does-one-install-marklogic-8-on-ubuntu-14-04  
    2. `sudo apt-get install alien`  
    3. `sudo alien --to-deb --verbose [filename]`  
  1. Step 1
    1. `sudo dpkg -i [packagename]`  
3. Run:  
  1. `sudo /etc/init.d/MarkLogic start`





