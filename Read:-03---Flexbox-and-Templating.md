## Handlebars.js

It is a template engine that helps you write cleaner code. To attach it to your code, you can do the same thing as you do with chart.js or jQuery. You grab the CDN version and put it in a `<script>` tag in your html.

### Templates
To add templates you add a `<script>`and set a "type" to it. Expressions are inputted using double or triple curly braces. Expressions let handlebar.js to include the value of the variable.

### Expression
`{{ }}` - HTML will get escaped by the handlebars. Will show tags.  
`{{{ }}}`- will print the raw html. 

### Context
Objects where properties are included in curly braces are looked up then the object is passed into the template.  
`#each` and `#with` - lets you access the properties of the object directly

### Helpers
Helpers are JS functions that you can call from your template. Ex: `{{helper name}}`

### Block helpers
Like regular helpers but they have an open and close tags and can change the information in them. Syntax: `handlebars.registerHelper()` It uses 2nd parameter of the callback func.