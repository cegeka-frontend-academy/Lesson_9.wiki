1. NPM

- install Node
- install momentjs, lodash

- install typescript as global dependency and use it: create a .ts file, create a class tsc [filename.ts]
- install webpack as development dependency, this will help you to prepare for the next step

---

2. Webpack

- import a function from lodash (ex camelCase )
- setup webpack
- run with npm and adjust index.html to include the generated new file
-------


3. Webpack- customization
- create webpack.config
- configure & run the app
- reference the generated bundle file in index.html & run it
- examine the "dist" folder
------
4. Webpack- loader
- install sass-loader and node-sass
- add as loader in webpack

--------
5. Webpack - Automation
- install webpack-dev-server
- configure it in webpack.config.js
- demonstrate live bundling & reloading capabilities

--------
6. Webpack Plugin 
- install html-webpack-plugin
- configure in webpack.config.js
- take care of cashing
- be carefull to auto clean
- create template.html
- run the solution

----------------------

7. More build tools
- in webpack.config.js add source-map capability
- install babel as a DEV dependency
- modes: development vs prod
- bundle analyzer