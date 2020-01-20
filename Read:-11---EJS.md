## EJS

To start:  
1. npm init -y 
2. npm install -S express body-parser cors ejs
3. require and app.use as needed in server.js
4. app.set('views', path.join(_dirname, 'views)); - a module that connects paths together
5. app.set('view engine', 'ejs', index.ejs
6. set up route and app.listen

**Evaluate Injected Variable**  
1. response.render takes 3 parameters-> view, object, callback
2. the func has an object of key value pairs. And your key goes into the index.ejs with the syntax of `<%= key %>`
3. The value string will render on localhost:8000.

**loops arrays**  
1. If you have an array of objects and want to append it to an li,
2. right after the `ul` tag, `<% for (var person of people) { %>`
3. in the `li` you would be something like `<%= person.name %>` and `<% } %>` right after the `li`

**if/else**  
1. `<% if(person.name === 'dave) {'%>`
2. `<% } else { %>` right after the `li`
3. If you want any strings, it goes outside of the ejs syntax 

**layouts**  
1. file of layout.ejs
2. npm i -S express-ejs-layouts
3. var expressLayout = require('express-ejs-layouts');
4. add.use(expressLayouts)
5. `<%- body %>` in html
6. Then you can route, in the server,js and 

**partials**  
1. <% include('partials/onepartial') %> - looks directory partial and look for ejs file called onepartial.
2. Can be used to reusable text.


