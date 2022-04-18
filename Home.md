1. NPM

- install Node
- install momentjs, lodash

- install typescript as global dependency and use it: create a .ts file, create a class tsc [filename.ts]
- install webpack as development dependency, this will help you to prepare for the next step

---

2. Webpack

- for testing the bundling with other libraries, import a function from lodash (ex camelCase ) in src/index.js and use it
- Create the file, webpack.config.js with the contents:

module.exports = {
	entry: /* TODO: path to the developed file app.js or index.js */ 
	output: {
		filename: /* TODO: destination for generated bundle */
	}
} 
- generate with webpack the dist build ( with npm build command) 
- create index.html under dist folder, and reference the generated js. Then run the index.html in browser
- you can do a comparison between referencing inside index.html the developed src/index.js vs referencing the generated .js file in the bundle

------
3. Webpack- loader
- install sass-loader and node-sass
- add as loader in webpack.config.js
- create a .scss under src/styles file and write your code and save it (ex style.scss)
- reference it inside your src/index.js file (ex import "./styles/style.scss") 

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