* `/etc/hosts`: add `4waterdev.org` to the line starting `127.0.0.1`
* create `/etc/apache2/vhosts.d/01_4water_vhost.conf` and add (substituting correct path for `ADD YOUR LOCAL APP HERE`, e.g. `/var/www/localhost/htdocs/4waterdev` or similar):
```
<IfDefine 4WATER_VHOST>
<VirtualHost *:80>
	DocumentRoot ADD_YOUR_LOCAL_APP_PATH_HERE
	ServerName 4waterdev.org
	<Directory ADD_YOUR_LOCAL_APP_PATH_HERE>
                DirectoryIndex index.php
                AllowOverride All
                Require all granted
        </Directory>	
</VirtualHost>
</IfDefine>
```
* `/etc/conf.d/apache2`: add to line starting `APACHE2_OPTS`: `-D 4WATER_VHOST`
* restart apache `systemctl restart apache2`
* After all this, `4waterdev.org` in your browser should point to your local app ;) our production is on `4water.org`, so it's quite safe to know which environment I am in :)
* [Before Multisite migration] Then in Wordpress admin, simply going to `Settings -> General` and setting 'WordPress Address (URL)' and 'Site Address (URL)' to `4waterdev.org` should do (reference: [article](https://codex.wordpress.org/Changing_The_Site_URL))!!
* [After Multisite migration] There are no longer Website URL fields in `Settings -> General`, and the only way to make sure all is correct is to go through our DB (reference: [article](https://codex.wordpress.org/Moving_WordPress#Moving_WordPress_Multisite)). Fairly fast though, just go through all your `wp_blogs`, `wp_options` and `wp_X_options` tables and replace the domains for `4waterdev.org` whenever applicable.
* `wp-config.php` and `.htaccess` (if present) are also suspects for changes, however at the time of writing, these files do not contain the domain name (instead `$_SERVER['HTTP_HOST']` interestingly works great for this purpose in `wp-config.php`)
* Also, `live2loc_settings.py` should have `http://4waterdev.org` as LOCAL_URL

_TIP: If you're experiencing some CORS security problem and most probably crashed JS, the reason why is that website acts like 4waterdev.org but is not from the domain.. If icons break, this is why :( Not sure about the fix ATM._