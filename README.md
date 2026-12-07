# TiddlyWiki

This repository contains a Node.js edition of TiddlyWiki. Your tiddlers are
stored as individual files in `wiki/tiddlers/` so they can be tracked with Git.

## Run locally

Install Node.js 20 or later, then run:

```sh
npm ci
npm start
```

Open <http://127.0.0.1:8080/> in your browser. Create or edit tiddlers and
click the checkmark to confirm each edit. The wiki syncs changes to the server
automatically; check the server status and wait for syncing to finish before
stopping it with Ctrl+C.

The server is bound to the local machine and has no authentication configured.
Do not expose it to the network without configuring authentication.

## Back up changes

After saving in the wiki, review and commit the files in `wiki/tiddlers/`:

```sh
git status
git add wiki/tiddlers
git commit -m "Update wiki"
git push
```

Wiki content committed to this repository is visible to anyone with access to
the repository. Avoid storing secrets or other sensitive information here.
