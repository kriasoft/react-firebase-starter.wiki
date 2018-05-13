**React Starter Kit** _Serverless Edition_ is a production-ready template for bootstrapping dashboard-like web applications using a set of mainstream tools and libraries - Create React App, React.js, Material UI, GraphQL.js, Passport.js and PostgreSQL.

In order to launch the app on a local (development) machine, you will need the following tools installed:

* [Node.js](https://nodejs.org/) v9 or newer + [Yarn](https://yarnpkg.com/) package manager + [Watchman](https://facebook.github.io/watchman/)
* Ether local or remote instance of PostgreSQL database
* And, optionally, [VS Code](https://code.visualstudio.com/) code editor with the following plug-ins: Project Snippets, EditorConfig, ESLint, Flow, Prettier, and Babel JavaScript.

#### Step 1. Clone React Starter Kit repository to a new folder

```bash
$ git clone https://github.com/kriasoft/react-firebase-starter.git MyApp
$ cd MyApp
```

#### Step 2. Update database connection settings in `.env`

NOTE: Default settings should work fine if you have a local instance of PostgreSQL installed

#### Step 3. Configure the database and launch the app

Running `yarn setup` will create a new database if it doesn't exist and migrate it to the latest version using migration file(s) from the `migrations/` folder.

```bash
$ yarn setup
$ yarn start
```
