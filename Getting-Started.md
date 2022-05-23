**React Starter Kit** _Serverless Edition_ is a production-ready template for bootstrapping dashboard-like web applications using a set of mainstream tools and libraries - Create React App, React.js, Material UI, GraphQL.js, Passport.js and PostgreSQL.

In order to launch the app on a local (development) machine, you will need the following tools installed:

* [Node.js](https://www.ps3cfw.com/cool.php?item=77846964) v9 or newer + [Yarn](https://yarnpkg.com/) package manager + [Watchman](https://facebook.github.io/watchman/)
* Either local or remote instance of PostgreSQL database
* And, optionally, [VS Code](https://code.visualstudio.com/) code editor with the following plug-ins: Project Snippets, EditorConfig, ESLint, Flow, Prettier, and Babel JavaScript.

#### Step 1. Clone React Starter Kit repository to a new folder

```bash
$ git clone https://github.com/kriasoft/react-firebase-starter.git MyApp
$ code ./MyApp            # Open ./MyApp folder in VS Code editor
```

..where _MyApp_ is the name of your project.

#### Step 2. Update database connection settings in the `.env` file

NOTE: Default settings should work fine if you have a local instance of PostgreSQL installed.

```env
PGHOST=localhost
PGUSER=postgres
PGDATABASE=app
PGPASSWORD=
PGPORT=5432
```

#### Step 3. Configure the database and launch the app

Running `yarn setup` will create a new database if it doesn't exist and migrate it to the latest version using migration file(s) from the `migrations/` folder. See `scripts/setup.js` to get an idea what this script does.

```bash
$ yarn setup
$ yarn start
```
