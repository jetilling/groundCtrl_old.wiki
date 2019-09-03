_NOTE: This Setup assumes you have Docker installed on your computer. If you do not have docker installed then please installed it here:_ https://docs.docker.com/install/

## Installing the app

1) First things first, let's clone the project down: `git@github.com:jetilling/groundCtrl.git`

2) `cd` into the `groundCtrl` repo and run `docker run --rm -v $(pwd):/app composer install --ignore-platform-reqs` This will create a `composer` docker container, install our Laravel dependencies and then remove the `composer` docker container. Expect this to take some time.
**NOTE:** If using Windows and GitBash, the PresentWorkingDirectory needs a forward slash like this: `docker run --rm -v /$(pwd):/app composer install --ignore-platform-reqs`

3) With our Laravel dependencies installed, copy `.env.example` file to a new `.env` file. Among other things, this file tells Laravel how to connect to the database (notice the database section. It should already be setup to use postgres and connect to the `groundCtrl` database).

4) Run `docker-compose up --build`. This will install and build the images for `app` (our Laravel app), `web` (our nginx server), and `postgres` (our database). Like step 2, expect this to take sometime.

5) Once that is built and running, open a second terminal and run `docker-compose exec app php artisan key:generate`. This will generate an unique app key.
**NOTE:** On Windows, you will need to use PowerShell or Cmd instead of GitBash (winpty capable terminal required).

6) Next we'll run any migrations: `docker-compose exec app php artisan migrate --seed`.
**NOTE:** On Windows, you will need to use PowerShell or Cmd instead of GitBash (winpty capable terminal required).

7) Install any npm packages: `docker-compose exec app npm install`

8) Compile the front end: `docker-compose exec app npm run dev` This will run and compile whatever can be found in `webpack.mix.js` Currently we're only mixing react. Then compile the Elm files: `elm make resources/elm/main.elm --output public/js/main.js` (This assumes you have Elm 0.19 installed)
**NOTE:** On Windows, you will need to use PowerShell or Cmd instead of GitBash (winpty capable terminal required).

9) You should be good to go! Open up `localhost:8080/register` and you should see the app. 

### Starting Up and Shutting Down

1) To start the app, make sure no other docker-compose containers are running, then run `docker-compose start`

2) To shut the app down, run `docker-compose stop`
