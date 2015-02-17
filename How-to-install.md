# How to install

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

#### Site type
* **wp** or **phpbb** or **vb** or **ipb** or **dle** or **mybb** or **smf** or **xenforo**
```
Example: $ws_config['type']='wp';
```

#### Authors
* This feature works only for wordpress blogs
* Add the id's of your uploaders (authors) comma separated
```
Example: $ws_config['wordpress_authors']='1,2,3';
```

#### Subcategories
* This feature works only for wordpress blogs
* Set this to true and you can add only the main category in cats.txt
```
Example: $ws_config['wordpress_subcategories']=true;
```

#### Latest Posts
* This feature works only for wordpress blogs
* Add the x number of days
* Show only posts posted in the last x days
```
Example: $ws_config['wordpress_latestposts']='30';
```

#### Site name
* The site name that you use when you submit to ddls
```
Example: $ws_config['sitename']='MyDomain';
```

#### Site url
* The site url that you use when you submit to ddls
* no http://
* no www.
* no trailing slashes
```
Example: $ws_config['siteurl']='mydomain.com';
```

#### Site Email
* The email that you use when you submit to ddls
```
Example: $ws_config['sitemail']='email@mydomain.com';
```

#### Url
* The url of your site
* trailing slash at the end /
```
Example: $ws_config['urlf']='http://www.mydomain.com/';
```

#### Limit
* Global limit used to submit to all ddls at once. Default 10
* Some ddls accept max 40 downloads so make sure how big you set this limit.
```
Example: $ws_config['limit']=50;
```

#### Group Limit
* Global group limit used group ddls from ddls.txt. Default 10
* The script is getting a timed out error on some shared hosts. To fix this i made the ddls groups. The ddls are grouped in groups of 10 ddls and you can select to submit to group #1, group #2 etc. If you still get timed out error it means that some ddls are down, remove those sites from ddls.txt
```
Example: $ws_config['group_limit']=10;
```

#### Curl
* Enable or disable curl option.
* If you disable curl all downloads will be submitted just with php.
```
Example: $ws_config['curl']=true;
```

#### Debug
* Enable this only when i ask. This will help me to find the problems with your install.
```
Example: $ws_config['debug']=false;
```