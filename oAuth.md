# oAuth

oAuth is the protocol PorchettaSocial uses to grant protection of datas and informations about users when they grant us the authorization to post on their social. 

Twitter and Tumblr use oAuth1Service, while Flickr uses oAuth2.

Differencies and technical informations can be found at: <a href="http://rauth.readthedocs.io/en/latest/api/#rauth.OAuth1Service"> Rauth Documentation </a>.

oAuth needs:

* Consumer Key

* Consumer Secret 

* Endpoint Urls

**Consumer Key** and **Consumer Secret** are private keys PorchettaSocial owns after a registration to public API console. They identificate PorchettaSocial as the application that's asking permissions, so that social networks know who we are. 

The **Endpoint Urls** are URLs (common format: http://website.dom/endpoint-for-API) waiting for Http requests, in specified formats. 

## Authorization Procedure

<p align="center">
<img src="https://github.com/MrSpadala/PorchettaSocial/blob/master/oAuth_Procedure.jpg">
</p>

## Connections 

Da inserie qui le documentazioni per oauth 


