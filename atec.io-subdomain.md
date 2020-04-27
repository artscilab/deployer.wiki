# Adding a subdomain to atec.io

This guide aims to help you add a subdomain to atec.io. It involves messing with configuration files on our server, so you'll need ssh access to it. You'll also need access to the lab's DigitalOcean team. Don't attempt this without reading through the guides linked at the bottom of this, and make sure you know what you are doing terminal-wise.

## Step 1
First, ssh into the server, and head to `/var/www/`.
If you run an `ls` here, you'll see folders for all the sites that we have. 

Create a new folder for your subdomain using `mkdir`. By default, the new folder will belong to the same group as your username (you can verify this with `ls -al` and in the third and fourth columns, you'll see your username. You want to change the group of the folder to `www-data` so that users in those group can access it. Such a user is the `git` user which has the authorization necessary for running our deploys. 

Change the group of your new folder to `www-data` by running `chgrp www-data <folder name>`. Create another folder inside that called `html` and change it's group to `www-data` as well. That folder is the actual webroot, and is where the static or php website should be served from. This is by lab convention.  

# Step 2
The next step is to add the name of your subdomain as an A-Record on DigitalOcean. 