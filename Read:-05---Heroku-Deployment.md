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
