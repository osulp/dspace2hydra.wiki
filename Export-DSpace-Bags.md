### Installation
* Replication Task Suite: https://github.com/DSpace/dspace-replicate
  * make sure it has solved the issue in this PR: https://github.com/DSpace/dspace-replicate/pull/18
* self-complied jar: 
  * /data0/dspace-home/dspace-3.0/lib/org/dspace/dspace-replicate/3.4.1/dspace-replicate-3.4.1.jar
  * cp dspace-replicate-3.4.1.jar /dspace/webapps/xmlui/WEB-INF/lib
  * sudo /etc/init.d/tomcat start
* Followed the instruction: https://wiki.duraspace.org/display/DSPACE/ReplicationTaskSuite#ReplicationTaskSuite-InstallationonDSpace3.x,4.xor5.x

### Export Bags
* Admin UI: https://wiki.duraspace.org/display/DSDOC4x/Curation+System#CurationSystem-IntheadminUI
* Command line: https://wiki.duraspace.org/display/DSDOC4x/Curation+System#CurationSystem-Onthecommandline
  * bin/dspace curate -t transmitaip -i 1957/60137 -v
