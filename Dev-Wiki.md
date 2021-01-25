## Introduction
Hello! I'm writing this to hopefully make your job of maintaining this website a bit easier. It's the first point of contact for tutees now that everything is virtual, so making sure that it’s up to date is very important. Even if everything’s back to in-person, it’s still the digital face of the Tutoring Center and we want to make it nice and presentable.

## Infrastructure
### Code/VCS
The website code is hosted in this GitHub repo. For outside contributors, fork the repo then feel free to make a PR for any changes you make. For any webmasters, once you get admin access (have an existing admin do so through Settings > Manage access) you can do whatever you'd like.

### Deployments
Deployments are done through [DeployHQ](https://www.deployhq.com/) and are triggered when any changes are made to the remote `mainline` branch in the repo (push, merge, etc.). Since we're on the free tier we get a max of 10 deployments ever 24 hours, so if you're planning on making a lot of changes at once just push once after you make all your commits. For any webmasters, the login information can be passed to you via LastPass. 

### Hosting
Everything's hosted on an Ubuntu 18 AWS instance that Jasper (a former tutor) setup Apache on. Its IP address is `54.71.224.129` and the domain name is http://tutoring.csc.calpoly.edu. Nothing really has to be done on the webmaster's part, but if you need to SSH in here's what Jasper had to say:

> To add more users, I recommend using SSH key-only (no password) accounts. This is done with:
>
> ```bash
> sudo adduser $USER --disabled-password
> sudo adduser $USER admin # If they should get sudo access
> ```
>
> And then adding their SSH pubic key to the new user's `~/.ssh/authorized_keys` file. Make sure to remove > users/change logins as necessary to keep it locked down.

## Development
### Important Directories
More information from Jasper:
> Most of the Apache stuff was left as is, and there's plenty of docs on the web
> on how to manage Apache (although make sure to read a few different sources
> before tweaking stuff).
>
> Content Root: `/var/www/tutoring/`
>
> SSL Stuff (do NOT make publicly accessible!): `/etc/ssl/private`

### Code Changes
Each webpage is tied to a directory in the content directory mentioned above. Ones that contain `index.html` files are treated as pages for the website, and can be accessed by navigating to `https://tutoring.csc.calpoly.edu/<DIR_NAME_HERE>/`. You can create, edit, and delete these files and folders and the website, once deployed, will reflect these changes. One thing to note is that you'll have to clear cookies to make changes appear if you've loaded the page before the deployment.

### Testing and Deploying
There aren't any automated tests set up, so you'll need to manually verify the changes before pushing. You can open the `index.html` files directly in a web browser and it will show what it will look like. As stated before, once you've made your desired changes, getting them into `mainline` will automatically trigger a deployment.

### Other sections
- Maybe do a section for each page of the website? and a section for general info?