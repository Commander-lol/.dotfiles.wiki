Shortcuts for interacting with the `node` and `npm` cli utilities

## Node
* `nov`: Print the version of node being used in the current terminal; alias for `node -v`
* _`setnode`_: Sets the NODE_VER environment variable (defined in [env.d/NODE_VER]())
* _`resetnode`_: Sets the NODE_VER environment variable based on the output of `nov`(defined in [env.d/NODE_VER]())

## NPM
* `npig`: Globally install node modules; alias for `npm install -g`
* `npis`: Locally install and save to `package.json` a number of node modules; alias for `npm install --save`
* `npid`: Locally install and save as a dev dependency to `package.json` a number of node modules; alias for `npm install --save-dev`
* `npms`: Run the `start` command defined in `package.json`; alias for `npm start`
* `npdev`: Run the `dev` command defined in `package.json`; alias for `npm run dev`
* `npv`: Print the version of npm being used in the current terminal; alias for `npm --version`