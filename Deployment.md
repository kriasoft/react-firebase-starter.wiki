## Deploying the app to [Google Cloud](https://cloud.google.com/) and/or [Firebase](https://firebase.google.com/)

#### 1. Create a new [GCP project](https://cloud.google.com/resource-manager/docs/creating-managing-projects) and [Cloud SQL](https://cloud.google.com/sql/docs/postgres/quickstart) database instance

#### 2. Install [Firebase CLI](https://firebase.google.com/docs/cli/) and authenticate (`firebase login`)

#### 3. Tweak environment variables in `.env` and/or `.env.production` files

#### 4. Set API keys and secrets via [Firebase Config API](https://firebase.google.com/docs/functions/config-env) for each of your GCP projects

```bash
$ firebase --project=example-prod functions:config:set \
    app.app_origin="https://example.com" \
    app.gcp_service_key="xxxxx" \
    app.gcp_server_key="xxxxx" \
    app.jwt_secret="xxxxx" \
    app.google_client_id="xxxxx" \
    app.google_client_secret="xxxxx" \
    app.facebook_app_id="xxxxx" \
    app.facebook_app_secret="xxxxx" \
    app.pgdatabase="xxxxx" \
    app.password="xxxxx"
```

These configuration settings will override and extend the default ones provided in `.env`/`.env.production` files.

#### 5. Finally, deploy the app by running

```bash
$ yarn deploy-test            # Deploys to the test/staging environment
$ yarn deploy-prod            # Deploys to the production environment
```

## Migrating database schema

```bash
$ yarn db-migrate --env=test  # Migrates TEST database to the latest version
$ yarn db-migrate --env=prod  # Migrates PROD database to the latest version
```