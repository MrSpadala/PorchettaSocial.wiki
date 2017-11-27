# PorchettaSocial Website

As you can see our website allows you to log in on three different social newtork, you can log out whenever you want and retire our authorization to post with your account. Log in buttons are connected with API Moduls throught a websocket, that's the channel where all the authentication procedure happens (to know more about how authentication works look at the links below).

**Choose file** button is an input form of type file which accepts images. Images are read as binary file and sent to Main Server with Http request (POST), here the binary file can be incapsulated into messages to the API Moduls. 

**Text area** is a textarea form, its content is a String sent to Main Server and used in messages for API Moduls. 

**Post with PorchettaSocial** button is the real http POST request, which send the content of text area and the image choosen. 

**Cancel** button allow you to erase easily every information in text area or upload image to restart from the beginning.

### Links

+ <a href="https://github.com/MrSpadala/PorchettaSocial/wiki/Main-Server">Main Server</a>

+ <a href="https://github.com/MrSpadala/PorchettaSocial/blob/master/MainServer/res/porchetta_website.html">PorchettaSocial Website's code</a>

+ <a href="https://github.com/MrSpadala/PorchettaSocial/wiki/API-Moduls">API Moduls</a>
