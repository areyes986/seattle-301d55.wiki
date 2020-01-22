## Sending Form Data
**Action Attribute of a Form**  
The action attribute says _where_ the data is going to get sent. It must be a valid relative or URl. If there is no attribute, data will be sent to the page that contains the form. Names and values are sent to the server and name=value pairs. The value of the action should be a file that can handle the data. The server responds by handling the data and loading the URL that is defined is the attribute that causes a new loaded pg. 

**Method Attribute of a Form**  
_How_ the data is sent is depends on the method attr. Form data can be transmitted using different methods. Most common are GET and POST. 

1. GET 
- used to ask the server to send back a resource. If the body is empty, if using get, the data sent to the server is appended to the url. Data is appended to url as name/value pairs. After the web address ends, a ? is included and the name/value pairs are separated by an &. Never use this for passwords or any other types of sensitive data.

2. POST
- used to talk to the server when asking for a response that takes in account of the data that is in the body. Data is appended to the body. No data is appended in the url. Used when sending large amounts to data.

**Retrieving Data, Server Side**  
The server receives a string that is parsed to get the data as list of key/value pairs. 
