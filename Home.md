Welcome to the DocusendPHP wiki!

# General Concepts

The purpose of the DocuSend REST API is to allow third-party developers to add the ability to send USPS from their applications. Instead of having to manually upload a file using the web interface found at www.docusend.biz, they can call commands that will do the same thing, allowing automation of jobs by adding the feature to an application that others use.

The API can be called from many programming languages—this repository contains an example in PHP. There are other languages available, please contact us to work with our developers. Generally speaking, it will be much easier to use a library than to call the REST API directly.

There is a test server, which should be used until your application has been tested. The test server is NOT secure, although the production server is, so please do not send sensitive information to the test server.

# Getting Started

You must have a DocuSend account in order to work with the API. You can use the one you normally use for sending mail or create one [here](http://sandbox.docusend.biz/api/createaccount.php). Once you have your username/password combination, you will need to use those in your application. If you are using an API, you will log in with them. If not, they will have to be passed using AUTH_BASIC in the header. 

For documentation on the methods, etc,  you can go to our [SandBox](http://sandbox.docusend.biz/api/documentation/index.php).