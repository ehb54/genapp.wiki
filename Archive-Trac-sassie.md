# Sassie

> Legacy Trac archive page imported from `sassie`. Source: [https://genapp.rocks/wiki/wiki/sassie](https://genapp.rocks/wiki/wiki/sassie). Review age, links, and examples before treating as current.

# priority list

- n.b. revisit this list, as a lot has been completed in genappalpha or otherwise

## short list
 1. listbox default issue
 1. training input directory
 1. admin improvements
  - record more stats ... jobs submitted, total cpu, total disk used, date/time of last job submitted ?
  - add reporting to admin->user
  - cron'd submission
  - directed reports to email
  - admin->integrity
  - for clearing out manual runs and a placeholder for things that might crop up later
 1. report generation
  - qtwebkit or directly ?
  - email button on results ?
 [todo: pick from below]

## more
 1. cron df/du message
 1. demo site at amazon ?
 1. _textarea specific font controls (need monospace)
 1. test input update (seemed missing in Joseph's demo)
 1. issue with path selection when only one subdir... brings over topmost... 
 1. modal horizontal scrolling ...
 1. combo pdb trajectory widget
 1. pdb from db
 1. check html refresh
 1. timeout message & update email
 1. repeater issues
  - add logic to preserve repeat field data on integer repeater increment
  - add memory for hidden (e.g. via checkbox/listbox repeater) 1. add vm's to ganglia
 1. reset to defaults values not working in mmc for output
  - maybe just jmol?
  - also progress reset
 1. carriage return in text areas
 1. register captcha
  - email verification on registry
 1. file tool
  - add 'view' to contextmenu
  - add 'archive' to contextmenu
  - add ability to move files/directories about tree
 1. revisit job management
  - move to jstree style with right click for clear, reattach
  - job cancel
 1. min col width ?
  - http://stackoverflow.com/questions/56658/how-do-i-specify-in-html-or-css-the-absolute-minimum-width-of-a-table-cell
  - http://stackoverflow.com/questions/18367959/table-columns-setting-both-min-and-max-width-with-css
 1. administration
  - manage global running jobs, users etc
  - survive reboot of server for remote running jobs
 1. rpath multiple
 1. [clean up of html5 org for shared fs](Archive-Trac-mobile-entropy-setup#belowneedssomefuturecleanupautomation)
 1. file manager grid data [jstree-grid](https://github.com/deitch/jstree-grid)
  - add reattach of file manager for long compressions...
 1. cron'd clear of old jobs
 1. scroll to output area especially for file manager downloads when a big tree is shown
 1. better cache management for clients
 1. permission and ownership names in directives.json esp for group development
 1. namespace collision detection
 1. fix title open page on safari when logged in
 1. niceties
  - positive user feedback when typing in data to a login required form when not logged in 
  - about button (under powered by genapp?) with revision
  - [possibly handled] screen management - clearing after job etc
  - when opening extra tabs via title, propagate login info
  - save state of jmol objects and don't reload on redisplay
  - add last udp message to feedback attachments
  - more font selections
  - plot2d 
    - context-menu ?
    - lock in point coordinates
    - draw rectangle zoom 
    - x,y axis font
    - rotate y axis label
    - additional caps
  - motd
  - module testing warning 
 1. security
  - add logoff all tabs option
 1. fall 2015 
  - 2 column
 1. add client code to create 2nd ajax request when receiving certain error results
  - e.g. PHP code received no $_REQUEST
 1. move all error=> responses to messageboxes ?
 1. !__~ !|| ! &&
 1. job monitor improvements
  - active legend with highlight or show one curve
  - cancel jobs 
 1. admin user improvements
  - lockout ?
  - remove ?
 1. admin file manager for all user & anonymous file/log access
 1. harden network calls against various failures such as loss of network etc
  - better messages
 1. "types" error... add a more helpful message to genapp.pl in the case of use of an undefined type with source
 1. decrease false positives for security alert (seems to show up sometimes regularly after admin->users and then a reattach) 
 1. have seen reattach input failures (job monitor)
 1. automatic regression test generator from previously run jobs
  - shows difference
 1. listbox repeater duplicate list
 1. backup server, motd, etc.
 1. add ability to delete projects
 1. add ability to lock by "run" instead of project

## done
 1. [done] demo site
- [here](Archive-Trac-sassie-done)
