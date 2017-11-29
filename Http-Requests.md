# Http Requests

Main Server comunicates with the html page throught http requests to save temporary or permanent informations nedded to upload posts, like tokens. 

This informations are saved as cookies in JSON format and deleted once users log out from their social networks.

* GET is used to save temporary information: verify pin, request token and request token secret 
* POST is used to save permanent information: token and token secret
* DELETE is used to erase cookies when users log out

PUT is not supported. 

The website send text and image post throught POST http request.

## Cookies

The Cookie name is `porkett`, follow the format

 ```
{ 
    logged: ['social1','social2,...]
    social1:
    {
        info about social1
    }
    ...
 }
```

In this way PorchettaSocial knows on which social networks users are logged and can update or delete informations about specific social media using the right field.

### Links

+ <a href="https://github.com/MrSpadala/PorchettaSocial/wiki/Website">PorchettaSocial website</a>


