## Node
Node.js is a program used to carry out JavaScript on computers. It is built on Chrome's V8 engine. To install, the reading recommends using a _version manager_ that allows you to install multiple versions of Node and also lets you switch between them. [This link is provided using the version manager.](https://www.sitepoint.com/quick-tip-multiple-versions-node-nvm/) 

Node lets us use JavaScript on the server and has many other benefits.

**Node.js Execution Model**

 Node uses the _libuv_ library to execute a non-blocking behavior. It is single-threaded and Node always reacts to events and able to to handle multiple connections that happen at once.

**NPM**

Node comes with a package manage called npm(node package manager) for JavaScript. There are many JavaScript packages that are available for us to download. To download just enter `npm install -_____` and enter whatever package you would like to download in the blank. This downloads the package globally. 

To download a package locally for a project, enter `npm init -y` which will create the `package.json` file. Then you can enter `npm install _____ --save`.