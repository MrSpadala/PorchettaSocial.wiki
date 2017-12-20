# Main Server

## Description

Main Server is the central node of PorchettaSocial's application; it enables to save cookies for access tokens of the social networks and forwards messages from the client to the API Moduls. 

Users comunicates with the Main server throught http requests to:
+ Temporarily save request access tokens
+ Save tokens required to post images/texts
+ Delete cookies informations during log out 
+ Receive text/image to post 

The message received from the client has a list of selected social networks (the ones user want to post on), Main Server translate this list into routing keys for the queues where API Modules pick up messages. 
Queues are implemented by AMQP using default exchange; Main Server receives failure or success messages from one single queue where avery Social Network API submit its response. 

Messages from API Moduls to server have:
- Api identifier - to know on which social the post have succeded/failed
- Request identifier - to know which request the response is referred to
- Keyword - to know if an error occured and what type

### Connections

* <a href="https://github.com/MrSpadala/PorchettaSocial/wiki/Http-Requests"> Http Requests </a>

* <a href="https://github.com/MrSpadala/PorchettaSocial/wiki/AMQP-Queues"> AMQP Queues </a>

* <a href="https://github.com/MrSpadala/PorchettaSocial/wiki/Website"> html page</a>

* <a href="https://github.com/MrSpadala/PorchettaSocial/tree/master/MainServer"> Main Server's implementation </a>


