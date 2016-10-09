# Backend Team Tasks 1
The new cards added to the Trello this week with a green label on them (the backend label) will represent the tasks you have to finish by Sunday. Every member on the backend team has been added to each one, and there is a checklist on it to mark off when you've finished it. If you're the first person to start working on it, move it to the Doing category. When the last person has finished it, it can be moved to the Done category.

Each card should have some resources in the description to help with the resource process, and potentially some other relevant material. You are free to use this stuff and I can reccomend it personally, but if you already know the relevant material or find a better resource, you can do your own thing. 

## Task 1: Learn JavaScript Basics
To use Node, you will need to know JavaScript. You do not have to be an expert, but you should be familiar with the syntax enough that you can figure out what is going on if you spend some time reading code. There are several resources that I linked, but honestly, there are probably thousands of great tutorials, books, interactive sites, and videos online if you google for them.

## Task 2: Do a Node.js tutorial
I've linked to two great Node tutorials: [the art of node](https://github.com/maxogden/art-of-node) and [learnyounode](https://github.com/workshopper/learnyounode). Setting up your environment for a simple backend app shouldn't be difficult, but some of the concepts can be hard to grasp. Learnyounode should take you a good several hours and you will come out having a much stronger understand of the essential concepts to building this server. The art of node will provide some higher level explanations of what you are doing when you write Node apps.

I wrote some notes to go along with these tutorials. [Check them out here](https://github.com/Chordial/chordial/wiki/Making-your-first-Node-app).

## Task 3: Commit to the Backend repository
To do this, you will need to clone the Chordial backend repo with `git clone https://github.com/Chordial/chordial-backend`. Then you will need to check out the feature branch we are using for this task by doing `git checkout everyone-commits`.

Now, you need to add something to the source code, in the request router, to demonstrate that you have your Node environment set up and you're prepared to start working as a team. Take a look in **routes.js**. This is the router that tells the server what to send when a request is sent to a certain endpoint. I added my own response to an endpoint for my name:

	router.route('/rick').get((req, res) => {
	  res.json({ message: "help me I'm stuck inside the server😱" });
	}); 
	
Add an endpoint that corresponds to your name and sends some json message like that!

Now you need to check to make sure that the server is working and that you can access your endpoint. For that you will need to install [Docker](https://docs.docker.com/engine/installation/). Docker is basically a container that our server will run in so that we can all easily develop it and deploy it without having to worry about differences between our personal computer setups. Dependency hell is one of the biggest frustrations of Node.js and JavaScript development in general, so using Docker will save countless hours of hunting down files on your operating system.

After you have Docker installed, in the chordial-backend directory you should be to enter the command `sudo docker-compose up` and your server will run in a Docker container. Go to localhost:8080/yourname in your browser and make sure your endpoint is working.

After you have changed the files to add your endpoint, `git add <file>` the file you eddited and then commit them like `git commit -m "Add Rick's endpoint`, making sure to write a terse but descriptive, present-tense commit message. Then `git push origin everyone-commits` to push your new changes to the GitHub's version of the everyone-commits branch. Once everyone has finished this, we can do a real pull-request branch merge on Sunday!