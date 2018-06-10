Before deploying the app for the first time, ensure that all the required configuration variables (such as database connection settings) will be available at run-time. This way the exact same code can be deployed to production and staging/test environments.

```bash
$ firebase use dev
$ firebase functions:config:set app.origin="https://example.com"
$ firebase functions:config:set db.database="..."
$ firebase functions:config:set db.user="..."
$ firebase functions:config:set db.password="..."
$ firebase functions:config:set google.client_id="..."
$ firebase functions:config:set google.client_secret="..."
$ firebase functions:config:set facebook.app_id="..."
$ firebase functions:config:set facebook.app_secret="..."
```

Afterward, deploy the app as described in README:

```bash
$ yarn deploy         # Deploys to stating/test environment
$ yarn deploy-prod    # Deploys to production environment
```