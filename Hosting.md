How do you set up the Digital Ocean or AWS server?
For this project, we chose to go with Digital Ocean because of its simplicity and power. Digital Ocean is deemed to be a robust computing platform for the cloud, which is used by many popular tech giants and if we wanted to get used to industry-wide standards, then one of the best ways to learn is to use the technologies that they use themselves. Digital Ocean provides high performance virtual machines while retaining a simplistic set up as well as excellent customer support. To set up the server, we followed these steps:

## Account Creation
1. Navigate to digitalocean.com
2. Create an account.

## Add Promotional Code
1. Navigate to the github student developer back and grab the promotional code for $50 in credit.
2. Navigate to <a href="https://cloud.digitalocean.com/settings/billing">here</a> and enter the code in the _promotional code_ field.

## Create a Droplet
1. Navigate back to digitalocean.com and click _"Create Droplet"_.
2. Here you will be given a few different options.
 * First we selected the default Ubuntu distributed.
 * We then selected the 0 a month package, which includes 1 GB CPU, 30 GB SSD and 2 TB transfer. We felt this was enough for our project.
 * Then we selected New York region 2 as the location for our server - no reason really, though the server should be closest to where your users will be.
 * Lastly, we specified the hostname as _"swe-imdb"_ for simplicity purposes and created the droplet.
3. Once the droplet was created, were emailed with the IP address and password of our server.

## Log into the Droplet
1. To log into the Droplet, we typed `ssh root@ipaddress`.
2. After that, we entered the password that Digital Ocean provided for us. We were immediately prompted to change the password.

## Getting the Droplet Set Up
1. To get the Droplet set up, we followed all of the necessary install information located in the README - same process for our local development environments.
2. We then used `git clone` to clone our project repo onto our Droplet, where everything we needed was located in the project folder.
3. Once we had this, we ran the following commands:
 * `npm install` to install all npm related dependencies.
 * `bower install` to install all bower related dependencies.

## Making the Website Live
1. To get the site up and running, we first had to change a few things:
 * First, we changed the host number to `0.0.0.0`. 
 * Next, we changed the port number to `80`. This is because our domain points to port 80 by default.

## Run the Website as a Background Process
1. To make it easy to develop on the Droplet, we used the command `python3 run.py &` to run the website as a background process.
2. When we want to kill the process, we use the command `fuser -k 80/tcp`, which kills any processes currently using port `80`.

This was it! Digital Ocean is pretty simple and we'd recommend it to anyone! Digital Ocean proves to be a much easier cloud computing platform versus Amazon Web Services and is great for developers who need to deploy quickly and still have the ability to scale their application.



