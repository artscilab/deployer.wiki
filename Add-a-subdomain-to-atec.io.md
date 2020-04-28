# Adding a subdomain to atec.io

This guide aims to help you add a subdomain to atec.io. It involves messing with configuration files on our server, so you'll need ssh access to it. You'll also need access to the lab's DigitalOcean team. Don't attempt this without reading through the guides linked at the bottom of this, and make sure you know what you are doing terminal-wise.

## Step 1
The first step will be to add the name of the desired subdomain as an A-Record on DigitalOcean. 

Follow the following steps:
1. Login to DigitalOcean. You'll need to be added onto the ArtSciLab account. 
2. Use the profile picture button on the top right to switch to the ArtSciLab account.
3. Click on `Networking` on the left-hand sidebar. 
4. In the list of domains, click on the domain name you want to create the subdomain for. I'll use `atec.io` in this guide.
5. Under `Create new record`, find the `Hostname` text input, and enter the subdomain. As you type, you'll see the text under the input change to show you the resulting URL. If you enter "subdomain" it will show you "subdomain.atec.io".
6. Click on the box labeled `Will direct to` and choose the droplet you want it to direct to. Usually it's going to be atec.io. 
7. Leave the TTL as it is, unless you know what you are doing and want to change it. 
8. Click on the blue Create Record button. 
9. That sets up the domain name and lets DigitalOcean know to direct traffic at that address to the server.

# Step 2
The next thing we want to do is create a directory on the server to be the webroot of the project.
First, ssh into the server, and head to `/var/www/`.
If you run an `ls` here, you'll see folders for all the sites that we have. 

Create a new folder for your subdomain using `mkdir`. By default, the new folder will belong to the same group as your username (you can verify this with `ls -al` and in the third and fourth columns, you'll see your username. You want to change the group of the folder to `www-data` so that users in those group can access it. Such a user is the `git` user which has the authorization necessary for running our deploys. 

Change the group of your new folder to `www-data` by running `chgrp www-data <folder name>`. Create another folder inside that called `html` and change it's group to `www-data` as well. That folder is the actual webroot, and is where the static or php website should be served from. This is by lab convention.  
