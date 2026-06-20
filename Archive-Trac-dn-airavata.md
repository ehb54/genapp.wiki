# Dn Airavata

> Legacy Trac archive page imported from `dn_airavata`. Source: [https://genapp.rocks/wiki/wiki/dn_airavata](https://genapp.rocks/wiki/wiki/dn_airavata). Review age, links, and examples before treating as current.

# [Airavata](http://airavata.apache.org/) setup
- [Airavata api's](http://airavata.apache.org/documentation/api-docs/)
- [Abhishek & Priyanshu's notes](https://docs.google.com/document/d/1xmGorQjlllJB9nxlCg0zHJu7UKibuzjYDI_zowm5Yng/edit) 
- checkout code at $ prompt
```
git clone https://github.com/apache/airavata
cd airavata
git pull
git checkout airavata-0.15-release-branch
```
  - shows current branch $ git branch   
- [build notes](http://airavata.apache.org/development/build.html) IGNORE XBAYA bits
- [PGA install](https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+02+-+Downloaded+Science+Gateway+with+Hosted+Airavata)
- get airavata running
  - install [rabbitmq](https://www.rabbitmq.com/download.html) [build server from source notes](http://www.rabbitmq.com/build-server.html) maybe binary is easier
  - start with # rabbitmq-server -detached
  - [https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+09+-+XBAYA+Quick-Start] steps 4-9 primarily
  - redefine derby port by usage (for port error on startup with 1527)
```
You need to change these two places
registry.jdbc.url=jdbc:derby://localhost:1527/experiment_catalog;create=true;user=airavata;password=<redacted>
appcatalog.jdbc.url=jdbc:derby://localhost:1527/app_catalog;create=true;user=airavata;password=<redacted>
```
  - work with derby database with [ij](http://db.apache.org/derby/papers/DerbyTut/ij_intro.html), e.g.:
```
     $ ij
     ij> connect 'jdbc:derby://localhost/experiment_catalog';
 -or-
     ij> connect 'jdbc:derby://localhost/app_catalog';
     ij> show tables;
     ij> select * from airavata.compute_resource;

or to save some typing
     ij> set schema airavata;
     ij> select * from compute_resource;
etc.
```
  - [dump derby data for 0.15](Archive-Trac-dn-airavata-derby-dump) [0.16](Archive-Trac-dn-airavata-0-16-derby-dump)
  - alternatively, mysql
  - [dump mysql data for 0.15](Archive-Trac-dn-airavata-mysql-dump)
  - credential store did not start error ok if not using credential store.
  - need to have some sort of credentials (not airavata-server.properties) to use resource specific user [see here](Archive-Trac-dn-airavata-credentials)
- remote airavata at gw61.iu.xsede.org
  - port 8930
  - ehb at slackgenpp key
  - airavata is installed under ultrascan user
  - [pga login](http://dev.test-drive.airavata.org/portal/ultrascan-somo/public/login)

- [Airavata q and a](Archive-Trac-dn-airavata-qa)

## future

- add gateway submit attributes
  - [google doc July 17 meeting](https://docs.google.com/document/d/1XLEdlfwklnJLKFEub1SFORqKyu2VvaiTTUuziEsQ6H4/edit#)
  - [report gateway stats page down to Science Gateway User Count: Perl Client](https://www.xsede.org/for-developers)
- possible RESTful interface
  - https://thrift.apache.org/tutorial/nodejs 
  - https://thrift.apache.org/tutorial/js some tutorials
