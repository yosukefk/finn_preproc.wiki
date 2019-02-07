# Known issues

List of run time error and remodies

### 1. raster import error

After long time of processing and VCF importing, it died like below


<pre>
440 of 443...
441 of 443...
442 of 443...
443 of 443...
</pre>

terminal has 

<pre>
INSERT 0 1
INSERT 0 1
CREATE INDEX
COMMIT
ANALYZE
psql: FATAL:  the database system is in recovery mode
FATAL:  the database system is in recovery mode
psql: FATAL:  the database system is in recovery mode
FATAL:  the database system is in recovery mode
psql: FATAL:  the database system is in recovery mode
FATAL:  the database system is in recovery mode
psql: FATAL:  the database system is in recovery mode
FATAL:  the database system is in recovery mode
Shapefile type: Polygon
Postgis type: MULTIPOLYGON[2]
</pre>


next command to use matplot lib had following error, no plots made
<pre>
Got this error: SSL SYSCALL error: EOF detected

Didn't work, use QGIS!
</pre>

the rest of task didnt run.

Thought that disk may have got full, but there are plenty of space.

So quite didn't know what happened

=>   
Plan for remedy
1. Rerun the parts following VCF
2. restart kernel, skip to the part where things died
3. rerun the import

=>
Resuls
1. got the same results, no matplotlib plot
2. 
3. 
