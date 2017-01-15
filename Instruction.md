#Native XML databases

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


