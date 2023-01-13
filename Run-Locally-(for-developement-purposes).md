## Run Locally (for developement purposes)

The proxy part of Kazwire will not work if you only do the following steps. (Support for that is coming soon!)
Install Node.js and NPM
Clone the repository with

```bash
git clone https://github.com/whos-evan/kazwire.git
```

Set the active directory to the cloned repository.

```bash
cd kazwire
```

Edit `uv.config.js` in the `./static/uv` folder to a working bare-server (e.g. `https://search.kazwire.com/bare/`).

```bash
nano static/uv/uv.config.js
```

Install the necessary packages using npm, build it, and run it.

```bash
npm install
npm run dev
```