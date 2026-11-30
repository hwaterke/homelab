# Owl Tavern

One Node container that serves the API and the web app behind a passphrase. The
image is built elsewhere and arrives in the registry already tested: CI runs the
typecheck, the linter and the test suite before it builds the image, and a failed
check means no image.

`appdata/` holds all of the app's data: the SQLite database and the files beside
it. It is mounted at `/data` in the container. It has no backup yet.

# Setup

## 1. Configure

```
cp example.env .env
chmod 600 .env
```

Set `REGISTRY` to the registry that holds the image. Leave `OWL_TAVERN_TAG`
commented out; it exists only for rollbacks.

`PASSPHRASE_HASH` is the scrypt hash of the login passphrase, made with the hash
script in the app repo. Changing it changes the passphrase.

## 2. Create the data folder

```
mkdir appdata
```

Do this before the first start. Docker creates a missing bind source as root, and
the app runs as uid 1000, so it could not write there.

## 3. Start it

```
docker compose up -d
```

The image is public, so no `docker login` is needed to pull it.

# Deploying

`deploy.sh` is the whole deploy: pull, restart, show the result, then call the
health route and fail if it does not answer. It is what CI runs, as
`deploy owl-tavern` through the deploy dispatcher.

Run it by hand the same way:

```
./deploy.sh
```

# Rolling back

Every build is also tagged with its short commit sha. To go back to one:

```
OWL_TAVERN_TAG=<short sha>   # in .env
docker compose up -d
```

**Take the line out again once `latest` is fixed.** `deploy.sh` reads `.env` on
every run, so while the pin is there each new deploy re-deploys the pinned build
and reports success.
