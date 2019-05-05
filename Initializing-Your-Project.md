# Initializing Your Project

If you followed the [first part of the guide](https://github.com/RyanNerd/willow/wiki/Willow-Framework-Guide) you were able to send a request via a web browser and got a JSON response.
This is just a sample 'hello world' that ships with Willow.

## 🏁 Database Initialization
Let's initialize your project. In a terminal window at the root of your project run this:

Linux/Mac 
`./willow willow:init`

Windows (untested)
`willow willow:init`

When you run this command you will be prompted for the **database credentials** to a running MySQL/MariaDB database.







### 📦 Deployment
Once you have your project working in development here are the recommendations for deploying to production.
* Place your project in a managed repository such as Github.
* In the production enviroment pull the repo.
* Make a copy of the `.env` file or use the included `env-example` file filling in the values for your production environment.
* Follow the guides for [Slim](http://slimframework.com) for your chosen web server.
* If you configure your web server to handle CORS then you may want to remove CORS handling from `app/Main/app.php`
