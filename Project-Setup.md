## Local Environment Setup

1. Set up local server space for _http://sitename.localhost_
    - Create _sitename_ folder
    - Create local certificate   
        `cd /opt/homebrew/etc/httpd/certs`  
        `mkcert sitename.localhost`
    - Add local virtual host  
        `sublime /opt/homebrew/etc/httpd/extra/httpd-vhosts.conf`
    - Restart Apache   
        `brew services restart httpd`
    - Create empty local database named _wp_sitename_
2. Clone boilerplate repo into site folder  
`git clone https://github.com/LandslideCreative/boilerplate.git .`
3. Change to relevant branch (if necessary)
4. Delete existing _.git_ folder and run `git init` initialize new repository
5. Add _.htaccess_ to the _.gitignore_ file
6. Add wp-config files to _/core_ and update DB info in _wp-config-local.php_
7. Update plugin and theme info to reflect the current project
    - Theme folder name, _style.css_ & _screenshot.png_
    - Plugin folder name, plugin file name and metadata
8. Update **LOCALHOST** variable in _config.yml_ (in theme)
9. Add _config.yml_ to the theme _.gitignore_ file and remove _dist/_ from it
10. Run `npm install` (using node 18) and `npm run build` in theme folder to save changes to _dist/_
11. Install Wordpress by going to the virtual host URL and entering the primary user and email address
12. Run `composer update` in the root of the project
13. Add files to repo and push to newly created private remote GitHub repository

## Wordpress Set-Up
1. Change to project theme
2. Enable project plugin
3. Sync ACF fields
