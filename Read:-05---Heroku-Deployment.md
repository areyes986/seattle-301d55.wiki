## Heroku 
It is used to web servers using **Node.js.** Node.js helps us make a simple server and networking applications that is written in JavaScript. Heroku helps turn your local server into the world wide server!  

**How to set up Heroku for a Mac**  
1. In your terminal, enter: `brew install heroku/brew/heroku`
2. You can login to Heroku by entering `heroku login` into your terminal and it should open up the page in your web browser for you to login.
3. Before using Heroku, make you that you have node, npm, and git installed first. 
4. To clone your local project that you can deploy to Heroku, just go ahead and `git clone` your repo and `cd` into that file.

**Deploying using Heroku**  
1. Enter `heroku create` into your terminal
2. Now you can push it. `git push heroku master`
3. Now you can open your deployed app by entering `heroku open`

**Building your server**  
First you should create a js file and enter in the correct packages in which we use the express package right now for our projects. In your file after `'use strict';` you enter `var express = require("express");` Then you create a quick function to make sure that the server is up and running. In the reading the example looks like this:  
`http.createServer(function(request, response) {  
  response.writeHead(200, {"Content-Type": "text/plain"});  
  response.write("It's alive!");  
  response.end();  
}).listen(3000);`  

Now when you open up your web browser, just enter http://localhost:3000/ and if you see the "It's alive" or whatever you entered in as a string, you are connected!
