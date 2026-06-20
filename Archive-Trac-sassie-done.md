# Sassie Done

> Legacy Trac archive page imported from `sassie_done`. Source: [https://genapp.rocks/wiki/wiki/sassie_done](https://genapp.rocks/wiki/wiki/sassie_done). Review age, links, and examples before treating as current.

## sassie implementation "done"

 1. [done] need "splash" page for [genapp](http://genapp.rocks)
 1. [done] minimal job management
  - [done] if user is in appconfig:admins[]
 1. [done] finish [ssl conversion](Archive-Trac-dn-ws)
  - [done] have fallback / /etc/httpd.conf.nossl , comment usewss in directives.json in sassie2, sassie2test, move appconfig.json ws port from 37777 back to 8080, reget, restart httpd, restart ws_start.sh
 1. [done rev 472] combine and minify all js
 1. [done rev 472] [png combiner](Archive-Trac-dn-png-combine)
 1. [done] fix help on repeaters
 1. [done rev 469] [charmm approval system](Archive-Trac-charmm-notes) via [general licensing scheme](Archive-Trac-license-notes)
 1. [done rev 453] add feedback events as attachment
  - also fixed sticky progressbar in user config and other places it might be happening 
    - mainly popup "modals"
    - it would keep showing at 100% (full bar) after job completion
 1. [in testing] messaging for text areas in all modules
 1. [done] mobile entropy 
  - [setup notes](Archive-Trac-mobile-entropy-setup) 
  - [testing notes](Archive-Trac-mobile-entropy-testing) 
 1. [done rev 423] file download better user messaging for big file compression
 1. [done rev 421] [reattach with input display](Archive-Trac-reattach-update-notes)
 1. [done rev 421] repeater issues
  - [done] add support for remote or global repeater
  - [done] support of integer repeater under listbox
  - [done] out of order repeater additions under checkbox
 1. [done] file tree, shift control selection
 1. [done] sync for integer repeaters
 1. [done] label repeat
 1. [done] plotting advancements (axis labels)
  - [done] needs logscale
 1. [done] udp append text messaging with reattach
  - [done] add rows to defaults
 1. [done] pdbscan
  - [done] jsmol issue
 1. [done] fix to : logoff logs-off all windows for the session (i.e. webbrowser instance, even other logged in instances [e.g. same or different users] on same webserver[e.g. sassie2 & sassie2test] )
 1. [done] hider logic for "forgot password"
 1. [done] hover help on module buttons, application icons
 1. [done] help additions ticket #48
  - [done] feedback e-mail address, and subject as input fields
  - [done] add browser info ip and other data as available (current project)
  - [done] add event log
  - [done] select recent job with module and attachments
  - [done] google groups register
  - [done] when someone registers or changes their email address send an admin email with their email
 1. [done] docs tab with appconfig href
  - [done] module help url
 1. [done] default no_project_selected in user config
 1. [done] _progress udp to database and display in job manager
 1. [done] footer
 1. [done] (+ added login check) check locked project before submission (some means of identification or lockout of submit)
 1. [done] file tool large # of files
  - [done] add date/time of fs
 1. [done] advanced file widget (client side & hosted)
  - [done] add ability to select a path
  - [postponed] replace standard button and text with custom [see 1st comment here](Archive-Trac-fieldnotes-lrfile#comments)
 1. [done] center application title
