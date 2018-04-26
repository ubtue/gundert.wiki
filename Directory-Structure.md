Dir|Subdir|Purpose
---|---|---
git-config|hooks|replacement for .git/hooks, e.g. to automatically clean displaytext+page cache on git pull
lang||localized display texts (ini files)
lib||PHP classes
public||Everything that needs to be directly accessible from the web
public|cache|Cache files, like displaytexts for javascript (created from lang\ ini files) or the pagetree with page settings. (this should be used as root directory for web server configuration)
public|css|CSS files.
public|fonts|Font files, needed e.g. to display special characters in malayalam and other non-unicode languages.
public|img|Images
public|js|JavaScript files
public|vendor|symlinks to \vendor subdirectories, if libraries are needed to be public. Also contains some non-composer libraries, like the generic uni tuebingen styles.
tpl||Page templates
tpl|parts|Page template parts. Can be used as whole page (by symlinking) or referenced as variable (as variable not yet implemented).
vendor||external libraries. this directory is created & maintained by composer.
