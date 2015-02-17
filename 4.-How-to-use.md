#### Submitting from one category
![](http://i.imgur.com/zPLOT.png)
* You can choose to submit to all ddls or only to one. If you choose to submit to all ddls the limit is the one that you set in config.php else the limit will be the one from the ddls.txt
![](http://i.imgur.com/XxEr1.png)
* You can choose the category/forum from where you want to submit
![](http://i.imgur.com/y8AjH.png)
* You can add all posts from page by clicking the "Add All" button or you can select which you want to add by clicking on each post.
* Posts skipping id the ddl doesn't accept the type
    * If you select to submit to all ddls and some ddls doesn't accept porn that ddl will be skipped or will be submitted only the posts that are accepted by that ddl


#### Submiting from all categories
![](http://i.imgur.com/mSjuU.png)
* Latest posts from all categories will be displayed
* For example: the limit is 10 posts and you have 5 categories -> will be displayed latest 2 posts from each category

#### Saved posts
* The posts are saved only if the script find the word that you added for each ddl in ddls.txt
* For example: for Twilight the message will be "submitted with success" because this is the message that you will see on twilight when the downloads are accepted
* You will have to check for every ddl something unique so that the script can check and see if the downloads are accepted

#### Extra steps for dle
* Add in .htaccess after RewriteEngine On
```
RewriteRule ^wsubmitter/$ wsubmitter/ [L]
RewriteRule ^wsubmitter/(.*)$ wsubmitter/$1 [L]
```
* If you renamed your wsubmitter folder to something else, add that folder name instead of "wsubmitter"