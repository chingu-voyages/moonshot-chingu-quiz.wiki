# Setting up your local environment for our Database

### If you are interested in contributing in the area of API routes, Database, Schema, etc. this is the place to begin! Our wonderful back-end team has setup a Docker Image that will give you everything you need to start working with our database. 

#### Prerequisites 
First things first ... you will need [Docker](https://www.docker.com/get-started) installed. This will allow you to run a few simple commands and have our database available locally for trying out your new code in a safe environment.

#### Once Docker is installed follow these steps:
1. Fork this project as described in the 'First Setup' section of the [README](https://github.com/chingu-voyages/moonshot-chingu-quiz#instructions)
> Note that when you get to Step 4 (`npm run dev-setup') the initial install might take a good amount of time as you will be pulling down all the needed npm packages as well as the Docker setup. 

2. In your Editor / IDE navigate to the `moonshot-chingu-quiz > server` folder

3. If you don't have an `.env` file (not the `.env.example` ,  we will need that next) create one in the server folder

4. Open the `.env.example` file and copy the contents to your new `.env` file and save
> We have provided the `.env.example` file as `.env` is not tracked by git for security reasons. The credentials provided in the example file will only work with the local database we are setting up now.

5. If the `npm run dev-setup` from command earlier started any of the dev servers stop those for now. You will fire them back up in a few steps once everything is in place.

6. Check your Docker Dashboard and make sure `quiz_db` is running on port 5432. If it is not run the following command in your command line from the root folder of the project: `npm run db-setup`. This will ensure Docker is setup and running in order to receive / respond to your server requests.

7. Once Docker is running enter the following command in your command line from the root folder of the project: `npm run dev`. This will start the front and back end development servers.

8. Once all the things are running you are all setup! You can verify the server and database are ready by running a GET request with [Postman](https://www.postman.com/downloads/) to the following route: `http://localhost:5000/api/v1/quiz`. You should get something other than an error back (possibly just an empty array).

You can add your own data for testing by running a POST request to the same route (`http://localhost:5000/api/v1/quiz`). Be sure to follow the data structure found in the `moonshot-chingu-quiz > server > quiz_examples > javascript_quiz.json` file as you will receive a 'malformed' error otherwise.

#### Woot!
You should be all set! Get on the [issue board](https://github.com/chingu-voyages/moonshot-chingu-quiz/issues) and find you something that looks fun and start hacking away. <br />
And remember, we are here to help. Raise questions in the issue board so the community can grow and learn together!