Welcome to the R2D2BC wiki!

## GitHub Package Registry

[Configuring NPM for use with GitHub Package Registry](https://help.github.com/en/github/managing-packages-with-github-package-registry/configuring-npm-for-use-with-github-package-registry)<br>
[Installing a package from GitHub Package Registry](https://help.github.com/en/github/managing-packages-with-github-package-registry/configuring-npm-for-use-with-github-package-registry#installing-a-package)

**Install from the command line:**

	$ npm install @d-i-t-a/reader@1.0.1

**Install via package.json:**

	"@d-i-t-a/reader": "1.0.1"

1. [Initialize Reader](https://github.com/d-i-t-a/R2D2BC/wiki/Initialize-Reader)
2. [Injectables](https://github.com/d-i-t-a/R2D2BC/wiki/Injectables)
   1. Readium CSS
   2. Footnotes
   3. Glossary
   4. Fonts
3. [Reader API](https://github.com/d-i-t-a/R2D2BC/wiki/Reader-API)
   1. User Settings API
   2. Navigator API
   3. Bookmark API
4. [Callback API](https://github.com/d-i-t-a/R2D2BC/wiki/Callback-API)
5. [Modules](https://github.com/d-i-t-a/R2D2BC/wiki/Modules)
   1. Bookmarks



## Quickstart (Developer)

Clone this repo, then

```
npm install
```

## Examples

Examples demonstrate how this webpub-viewer can be used:

1. with assets served by r2-streamer-js (in-memory model);

### Streamed

The `examples/streamed` folder contains the webpub-viewer (`readers/viewer` folder), the r2-streamer-js (ES6/ES2015 bundle in `server` folder) and example files (`epubs` folder).

In this example, assets are served by the r2-streamer-js (in-memory model).

This example runs on `http`.

#### Usage

- Generate injecables (`npm run injectables`)
- Update the web reader files if needed (`npm run examples`)
- Start the server with `npm run streamed`
```
npm run build && npm run injectables && npm run examples && npm run streamed
```
- Open http://localhost:4444 in the browser
- Pick a publication
- You can see its manifest (`json`) and open it in the webpub-viewer of your choice
- To stop the server, type `ctrl + c`


## Icons

Icons used in the shared version are part of the official [Material Design Icons](https://material.io/tools/icons/?style=outline) collection (outline version).
