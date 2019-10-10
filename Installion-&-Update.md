# Installion
## PluginLibrary
Make sure you have the latest version of the PluginLibrary. 

You don't have PluginLibrary? You can download from here:

https://raw.githubusercontent.com/frostschutz/MyBB-PluginLibrary/master/inc/plugins/pluginlibrary.php

Save this file and upload to this directory: MyBB Root/inc/plugins

## Install
Upload files to your MyBB root -> go your plugin manager -> Install & Activate: Auto Language Switcher.

### global.php editing fail. 
If you are get this error you can edit global.php yourself. 

Add this code:

`if(function_exists('otodil')) otodil();`

Under this code:

`$mybb->post_code = generate_post_check();`

## Test
You can test with the [Google Chrome extension called Quick Language Switcher](https://chrome.google.com/webstore/detail/quick-language-switcher/pmjbhfmaphnpbehdanbjphdcniaelfie). Don't forget you must clear your cookies before the test.

# Update
## Update 1.0, 1.1 and 1.2 to 1.2.1
Just upload new files.
## Update 1.0, 1.1, 1.2 and 1.2.1 to 1.2.2
Upload new files -> go plugins page -> find Auto Language Switcher -> click link below the warning.