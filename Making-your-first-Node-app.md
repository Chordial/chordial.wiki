# Notes on making your first Node app
These notes go with the [art of node](https://github.com/maxogden/art-of-node), particularly the [learnyounode](https://github.com/workshopper/learnyounode) interactive CLI learning tool. At a minimum, these should familiarize you with common Node.js, server-side development concepts like HTTP requests, asynchrous program design, and pecularities in programming JavaScript on the server side. You need read and do those tutorials. 

These notes also are a companion to a tutorial about using Express and MongoDB. You could use either [Michael Herman's tutorial](http://mherman.org/blog/2014/12/31/node-and-mongoose-a-primer/) or the [Scotch.io tutorial](http://mherman.org/blog/2014/12/31/node-and-mongoose-a-primer/).  The Scotch.io tutorial is more advanced, so it may benefit you to do both tutorials in order.


## Downloading and Installing
### Installing Node and npm
There are installation instructions online at the [npm website](https://docs.npmjs.com/getting-started/installing-node). This should be very straightforward, but let me know if you have any issues

In terms of the editor you use to edit your code, I reccomend [Atom](https://atom.io/). It's great and highly customizable. [Sublime Text 3](https://www.sublimetext.com/3) is also a great choice.

### Installing Mongodb
Install the Community Server from the [Mongodb website](https://www.mongodb.com/download-center). Alternatively, if you are a Mac user, install it using homebrew with `brew install mongodb`. Have a Mac but don't use Homebrew? [You should change that.](http://brew.sh) 

You may encounter errors when trying to run Mongodb; it is a relatively simple database, so these issues should be simple to google and troubleshoot.

## Server-side programming in Node
While in many ways programming a server is the same as programming any other desktop command line client, there are a wide range of concepts that are specific to server and web programming that you must be familiar with to understand how to write an HTTP API server in node.

### What is Node?
What Node.js actually **is** can be a little confusing when you are starting out. It's not a programming language, because we know that we use JavaScript to program in it. However, it's not a compiler or virtual machine, either. Rather, Node.js is a runtime environment, along with a set of tools and community surrounding it. Node.js provides shared libraries and resources that all Node programs are capable of using. It does not actually interpret or execute the JavaScript directly - that is done by the Google's V8 Engine.

Since it is widely used to build servers, much of the runtime environment Node provides are things oriented towards that purpose. Since internet connections are unreliable and slow compared to working with local memory, and user input complicates matters even further, Node provides an event-driven set of libraries and tools to write programs that operate asynchronously - i.e. they do not have to proceed in a linear way and wait on input or responses from connections.

#### What is npm?
npm is the Node.js package manager, and provides an easy way to download and share useful libraries with ease, as well as keep track of your projects dependencies. npm has tools to let you update the libraries your project relies on, resolve dependency issues, and a whole range of other stuff. npm is much more than a package manager - it is the toolkit of the Node developer.

On the [npm website](http://www.npmjs.com), you can search for just about anything and find a package that someone has already made that will do exactly what you are looking for. However, sometimes using a premade solution is not the best idea - frequently, coding it yourself gives you a better idea of how your program actually works.

### What is HTTP?
Broadly, HTTP is a protocol used for communication between computers, particularly over the internet. I'm sure you recognize it from seeing http:// in the URL bar of every website, and that is because HTTP is the protocol that is running behind the scenes of all webpages. You don't need to have a perfect understanding of HTTP to make an API, but you should know the basics. Check out these links to learn more, especially the first one:

- [Anatomy of an HTTP Transaction](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/)
- [What's HTTP?](https://geekexplains.blogspot.com/2008/06/whats-http-explain-http-request-and.html)
- [Wikipedia Simple HTTP entry](https://simple.wikipedia.org/wiki/Hypertext_Transfer_Protocol)

### What is an API?
>An **API** (Application Programming Interface) is best thought of as a contract provided by one piece of computer software to another.

>It's important to note that pieces of software can interact with or without an API.

>For example:

>>**Without API**:  
>>An app finds the current weather in London by opening http://www.weather.com/ and reading the webpage like a human does, interpreting the content.

>>**With API**:  
>>An app finds the current weather in London by sending a message to the weather.com API (in a structured format like JSON). The weather.com API then replies with a structured response.


>With an API, the exact structure of request and response is documented upfront by weather.com, and is likely to remain constant, regardless of whether the website changes its look and feel for human visitors.

>Without an API, my app relies on the website never changing its look. If it does,  my app may stop working because it can't parse (understand) the webpage anymore. Computers are only as smart as the software you write.

>So, the example with API is preferable because it's more robust. I know that my app will continue to work with the weather.com API, regardless of whether weather.com changes its web site

(provided by Chris Beach on Quora)

Most frequently, you will see the term API used in the context of a REST or RESTful API.

### What is a REST API?
A REST API is an API that follows a set of particular conventions, including requiring its requests and responses be in the HTTP protocol. Check out [this article](https://www.sitepoint.com/developers-rest-api/) and [this Stack Overflow post](https://stackoverflow.com/questions/671118/what-exactly-is-restful-programming) for a great rundown. 

The backend team will be developing a server that primarily functions as a REST API. Additionally, you will be sending requests to the Spotify and Nest APIs to work with playlists and reccomendations. You will also probably end up using a Facebook/Google/etc API to let users login via social media. It is vital that you understand how REST APIs work and what they are for.

### What is Express?
[Express](http://expressjs.com/) is a very lightweight framework for Node.js that helps you to build web applications or, in our case, a RESTful API. If you did the learnyounode tutorial, you saw how unwieldy it can be to directly deal with nodes http module. Express abstracts some of this to make building APIs much less repetitive, much more clean, and easier to work on.

#### Why not use a more robust framework?
If you have been googling Node.js API programming, you may have seen many, many different frameworks mentioned. While some of these frameworks powerful, well designed, and well-documented, they do not fit our use case. The larger a framework is, the more baggage that comes with it - meaning that when you run into an issue, you won't know how to solve it because you don't understand how your program actually works. Keeping things simple by using a light framework like Express will make it much easier to develop an API for the first time.

### What is MongoDB?
MongoDB is an open-source database software. Unlike more traditional relational databases like MySQL and PostgreSQL, MongoDB pretty much just stores your data the same way you would store data in an object in JavaScript - like a more advanced hashmap. While MongoDB is not without some real flaws, none of them should matter at this scale. It is widely used and has plenty of resources available.