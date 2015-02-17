#### Upload the files to your site

* As default the folder is named "wsubmitter". You can rename it how you want
* The folder must be uploaded to public_html (main folder where your site is hosted)

```
Example: public_html/wsubmitter
```
#### Upload your plugin
* Upload the plugin to inc/types/ folder
```
Example: public_html/wsubmitter/inc/types/
```

#### Add your details in config.php
```   
$ws_config['type']='';
$ws_config['wordpress_authors']='';
$ws_config['wordpress_subcategories']=false;
$ws_config['wordpress_latestposts']=30;
$ws_config['sitename']='Site Name';
$ws_config['siteurl']='siteurl.com';
$ws_config['sitemail']='email@siteurl.com';
$ws_config['urlf']='http://www.siteurl.com/';
$ws_config['limit']=10; 
$ws_config['group_limit']=10; 
$ws_config['curl']=false;
$ws_config['debug']=false;
```

#### Create logs folder
* Create a folder named "logs" in the inc folder
* Make this folder writable (chmod the folder to 777)
```
Example: public_html/wsubmitter/inc/logs/
```

#### Add your forums/categories in cats.txt

#### Add ddls where you want to submit in ddls.txt

#### Add the words that you want to remove from titles in words.txt

#### Add the special characters that you want to remove from titles in special_chars.txt