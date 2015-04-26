This page covers how to install a fresh copy of dG52 PHP and AJAX Poll software on your webserver, and how to configure it.

# Requirements
 * Webserver of choice (Apache, LightTPD, or others - must however support the features listed below)
 * PHP (version greater than 5.2 preferably)
 * MySQL database (version greater than 5.0 preferably)

# Installation
 * Copy the files you just checked out to your webserver in a directory of choice.
 * Using an [MySQL client of choice](http://www.google.com/search?q=mysql+clients) apply the [`system/install/install.sql`](../blob/master/system/install/install.sql) file to your MySQL database.
 * Edit the [`config.php`](../blob/master/config.php) file located in the root directory. Make sure that the `POLL_BASE_URL` definition is correctly set and that the credentials for your MySQL database are correctly entered.

You're done!

# Configuration
## Styling
All styling properties are made through the [`/themes/styles.css`](../blob/master/themes/styles.css). You can, through basic CSS, manipulate nearly all styling aspects of the main poll through this file.

## Templates
dG52 PHP and AJAX Poll uses template functionality to display and manage the user interface. Templates are small files with the `.tpl` extension holding regular XHTML (or HTML) code and PHP variables (labels enclosed in `%%`'s). Editing these give you access to the general layout of the poll as opposed to only being able to alter the stylistic aspects (with the `.css` file).

Templates are stored in the [`/themes/templates/`](../blob/master/themes/templates/) directory and can be edited using any text-editor.

### Adding labels
As mentioned previously, the template files hold labels enclosed in `%%`'s. These can be defined, or as we like to call it - *translated*, by simply editing the [`/system/includes/template_dictionary.php`](../blob/master/system/includes/template_dictionary.php) file. When editing the file, however, you must keep in mind that you need the correct syntax or else you will end up with PHP errors. The included dictionary file should be enough to get you going.