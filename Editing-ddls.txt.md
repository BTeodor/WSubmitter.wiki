* One ddl on each line
* Add the ddls like this: ddl submit url,ddl name,ddl type,ddl limit,ddl accept text
    * ddl submit url => is the submit url of the ddl
    * ddl name => is the name of the ddl
    * ddl type => is the type of the ddl
    * ddl limit => is the daily limit that you can send
    * ddl accept text => is the text that the script check to see if the downloads are accepted
```
Example of ddls.txt:
http://zunox.co/submit.php,Zunox,1,40,accepted
http://twilight.ws/submit.php,Twilight,1,40,submitted with success
http://linkplz.com/submit.php,Linkplz,1,40,submitted successfully
http://phazeddl.com/submit.php,PhazeDDL,4,50,THANK YOU
http://phazemp3.com/submit.php,PhazeMP3,3,50,THANK YOU
http://phazeporn.com/submit.php,PhazePorn,0,50,THANK YOU
```
* DDL types used in ddls.txt
    * 0 - Adult NOT allowed
    * 1 - Adult allowed
    * 2 - ONLY Adult allowed
    * 3 - ONLY MP3 allowed (for example: phazemp3)
    * 4 - NO MP3 | NO Adult (for example: phazeddl)