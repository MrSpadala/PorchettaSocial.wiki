# Http Requests

Main Server comunicates with the html page throught http requests to save temporary or permanent informations nedded to upload posts, like tokens. 

This informations are saved as cookies in JSON format and deleted once users log out from their social networks.

* GET is used to save temporary information: verify pin, request token and request token secret 
* POST is used to save permanent information: token and token secret

DELETE and PUT are not supported. 

