The Olog service will be a RESTful (stateless) web service. Data will be in the form of XML or JSON, depending on HTTP headers in request (“content-type”, “accepts”).  All business logic will be contained within the web service.

#	API  
### i. 	HTTP Methods ###
1.	GET: retrieve or find  
2.	PUT: create or update, replacing element  
3.	POST: create or update, subordinates element  
4.	DELETE: delete element  

### ii.	Ownership Restrictions  
1.	Logs require a user owner, while Logbooks require a group owner.  
2.	Only users that belong to the Logbook group can make or edit entries in that Logbook.  
3.	There are four groups that are specified in the sun-web.xml file for group association; admin, logbook, tags, logs.  If a user is in a particular group, they are allowed to add/modify/delete that resource (admin being all).  

### iii.	POST/PUT payload (PUT is a single <log/>)  
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<logs>
    <log createdDate="2011-09-09T02:18:04-04:00" id="568" level="Info" owner="me" version="0">
        <description>This is an entry about things.</description>
        <subject>Logbook Application</subject>
        <attachments/>
        <logbooks>
            <logbook name="ReA Maintenace" owner="reamntg"/>
            <logbook name="ReA Operations" owner="r3logbkg"/>
        </logbooks>
        <properties>
   <property name="component">
       <attributes>
<entry>
               <key>type</key>
               <value>coupler</value>
           </entry>
           <entry>
               <key>fieldname</key>
               <value>coupler 1</value>
           </entry>
       </attributes>
   </property>
   <property name="component">
       <attributes>
           <entry>
               <key>type</key>
               <value>coupler</value>
           </entry>
           <entry>
               <key>fieldname</key>
               <value>coupler 2</value>
           </entry>
       </attributes>
   </property>
</properties>
        <tags>
            <tag name="Cryomodule/cryostat"/>
        </tags>
    </log>
</logs>
```
### iv.	URLs
1.	…/logs?logbook=Operations&tag=cryostat&componentType=Room  
a.	GET: query with parameters  
b.	Wildcard characters “*” and “?” are allowed  
c.	Logbooks are “OR-ed”, while other parameters are “AND-ed”
d.      The complete list of search key words are as follow  
    1.  _?search=\<some text\>_ text from the description field 
    2.  _?id=\<123\>_ search for a specific log with id=123
    3.  _?tag=Alarm,CallIn_ search for log entire with tag Alarm OR CallIn
    4.  _?logbook=Fault Reports,Diagnositics_ search for log entire in logbook Fault Report or Diagnostics  
    5.  _?start=1477583223_ search for log entries after this unix epoc time 
    6.  _?end=1477583323_ search for log entires before this unix epoc time
    7.  _?history=true_ return all log entries with their edit hisotry
    8.  _?page=1_ return the 1st page of log entries that satisfy the query
    9.  _?limit=1000_ limit each page size to a 100 entries   
   e.g.  
   ```https://logbook.nsls2.bnl.gov/Olog-Operations/Olog/resources/logs?logbook=Fault Reports,Diagnositics&tag=Alarm,Call In/Called,FLOCO&start=1477583323&history=&page=1&limit=1000```


2.	…/logs  
a.	POST: Create or update entries with payload (```<logs/>```); returns entries with ids.  

3.	…/logs/{id}  
a.	GET: Returns entry with id  
b.	PUT: Create or replace entry with payload (```<log/>```)  
c.	DELETE: Deletes the entry with the given id (marked delete)  

4.	…/logbooks  
a.	GET: List Logbooks  
b.	POST: Create Logbooks (```<logbooks/>```)  

5.	…/logbooks/{name}  
a.	GET: Returns matching single Logbook  
b.	PUT: Create or replace Logbook with the given name  
c.	DELETE: Deletes the Logbook (marked delete)  

6.	…/tags  
a.	GET: List Tags  
b.	POST: Create Tags (```<tags/>```)  

7.	…/tags/{name}  
a.	GET: Returns matching single Tag  
b.	PUT: Create or replace Tag with the given name  
c.	DELETE: Deletes the Tag (marked delete)  

8.	…/properties  
a.	GET => get all property Names  

9.	…/properties/{propName}  
a.	PUT => Associate attribute(s) with property (Destructive)  
b.	POST => Same, not destructive   
c.	DELETE => Remove attribute from property (set as inactive)   
d.	GET => View attributes associated with a property  

10.	…/properties/{propName}/{logId}  
a.	PUT - add the payload property   
b.	DELETE - remove the property from the log  

11.	 …/attachements/{logId}  
a.	GET => list of attachments to log id  
b.	POST => post attachment to log id  

12.	 …/attachments/{logId}/{filename}  
a.	GET => get file attached to log  
b.	PUT => replace file attached to log  
c.	DELETE => delete file attached to log  

13.	 …/attachments/{logId}/{filename}:thumbnail  
a.	GET => get thumbnail of file attached to log  

