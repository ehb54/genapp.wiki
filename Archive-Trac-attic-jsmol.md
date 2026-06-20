# Attic Jsmol

> Legacy Trac archive page imported from `attic_jsmol`. Source: [https://genapp.rocks/wiki/wiki/attic_jsmol](https://genapp.rocks/wiki/wiki/attic_jsmol). Review age, links, and examples before treating as current.

# old jsmol notes

**Setting up Jmol
  - Setup - download the first one on the list https://eclipse.org/downloads/

  - Create Workspace

  - Follow the instructions from the link provided in order to setup eclipse with Jmol: http://wiki.jmol.org/index.php/Eclipse . During this process make sure you have the most up-to-date form of eclipse so that you can access the eclipse marketplace and install Svn Repository Exploring. You should install the one of the this link: http://marketplace.eclipse.org/content/subversive-svn-team-provider . 

  - From there you should be good to go, however the method of running the program in eclipse provided by the wiki link does not work. If you want to runt he program in eclipse, find the Jmol.java file under the src folder and in the org.openscience.jmol.app package. 


----


**Jmol App Tips and Commands

  - Multiple Structures:

      *There are two ways to load in multiple structures.Option 1 is to load in multiple files using the console. Format as shown with the command: load files "filename.pdb" "filename.pdb". Option 2 is to open all of the pdb files you want to use in a text editor and to put all of the text into one of the text editor pdb files. When you open the single pdb file in Jmol, all of the structures will be there

  - Viewing all the structures:

Use the "frame all" command to view all the structures at once. you can view one structure at a time using the "frame #" Be careful though, some structures have multiple conformations.

  - Translating:

      - To translate all structures use the "select all" command and do "translateSelected{# # #}" To select a single structure use the "select */#" command and use the "translateSelected{# # #}" command.The same can be done with rotateSelected.

  - Coordinates:

      - To view coordinate use "write coords" command, also you can use the "write coords "fileName"" command to input the coordinates into a separate text file for later usage.

  - Saving a Frame:

      - To save a single frame of just one structure or all structures, use the command "write frames {#} "anyfilename"" instead of # you can yous * to get all the structures. As of now the structure will be at the saved coordinates when it's re-opened, however it will be re-centered in the universe

      - You can also save a complete file (all structures) by going under the drop down menu by doing File>Export>Write State...


    Viewing all commands (in Jmol console) at this link: http://chemapps.stolaf.edu/jmol/docs/?ver=14.2#write
    Viewing Jmol Class Tree: https://www.cellmicrocosmos.org/download/cm2/doc/overview-tree.html


----

**Jmol Molecule Definition

  - In terms of the total structure, most of these classes seem to define this in the org.jmol.shapebio package.
  - In terms of a single molecule this seems to be defined in the org.jmol.shape package because it has classes pertaining to atoms, balls, axes, sticks, etc.

Further research is required. 


----

**Jmol Usage Notes

  - It is possible to load in multiple structures (pdb files) at once in a Jmol app.

      - It's possible to load in those multiple structures from separate pdb files or from a single pdb file that contains all structures (however having separate files per structure is much easier). Use the frame command to examine all the different structures together or separate.

      - It's possible to manipulate coordinates and save those coordinates of individual or multiple structuctures by saving a frame and writing the coordinates. (Look under Jmol App Tips and Commands to know how to do this in the console)

      - When saving the frame and coordinates of a structure, when that frame is opened by itself as a pdb, the structure will be re-centered in the middle of the universe, however do not fret, the structure still has the correct coordinates. When a second structure is loaded into Jmol with the structure that is supposed to have an altered position, both pdb will go to the correct locations in proportion to each other. 
    - To contact Jmol Devs: https://lists.sourceforge.net/lists/listinfo/jmol-users   <- you need an account first

    - Go Here to get pdb's to mess around with: http://www.rcsb.org/pdb/explore/explore.do?structureId=4ANB
    - Here is the Link to tons of different protein names: ftp://ftp.wwpdb.org/pub/pdb/derived_data/index/author.idx

 
    - Also, something I thought was cool is in the Jmol app if you go under file and save then you can export your jmol instance to a webpage as a function webpage: http://www.uwosh.edu/faculty_staff/gutow/Jmol_Web_Page_Maker/How-To/Make%20a%20ScriptButton%20Page/Make%20a%20ScriptButton%20Page.html


----

**Our JMenu/Console

  - A separate GUI would not work because the Jmol application is all in one window.
  - I believe that We've decided to just have the console open upon launch (Which I figured out in Jmol source code under the class: JmolPanel.java in the line vwr.getProperty("Data_API", "getAppConsole", Boolean.FALSE (or TRUE));
  - I also found that same line the Jsmol code and it can be changed to true as well. It can be found in the coreconsole.js file about mid-way down.
  - the Jmol and JSmol code, from what I've found aren't 1:1 because the console open automatically in my jmol, but not for JSmol.

  - Right now I'm trying to use Java2Script software: http://j2s.sourceforge.net/ to convert Jmol code from eclipse to javascript. http://j2s.sourceforge.net/articles/getting-started.html
  - could run into problems though cause Java2Script is onlyavaialble for Eclipse 3.5.* and 3.6.* and eclipse is at 3.8.* right now
  - As of now, I've downloaded an older version of eclipse in hopes it will work
  - Update: The Java2Script plugins now work, and with making code into htmls, but not with the jmol code. Not sure why, gives a series of errors when opening the html and in the jmol src files (when using a java2script project, but not a regular java project

  - Next is to figure out how to make the right click menu persistent and open without being right clicked.

  - seems like JSmol comes from jmol branch: http://wiki.jmol.org/index.php/Jmol_JavaScript_Object
