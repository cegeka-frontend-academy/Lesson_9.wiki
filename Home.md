1. NPM

- install Node
- install momentjs, lodash

- install typescript as global dependency and use it: create a .ts file, create a class tsc [filename.ts]
- install webpack as development dependency, this will help you to prepare for the next step

---

2. Webpack

- for testing the bundling with other libraries, import a function from lodash (ex camelCase )and use it in src/index.js 
- setup webpack inside package.json 
- Create the file, webpack.config.js with the following content:

`module.exports = {`
	`entry: /* TODO: path to the developed file app.js or index.js */ `
	`output: {`
		`filename: /* TODO: destination for generated bundle */`
	`}`
`} `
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
4. Webpack - Automation
- install webpack-dev-server
- configure it in webpack.config.js (devServer property)
- demonstrate live bundling & reloading capabilities by updating src/index.js

--------
5. Webpack Plugin 
- install html-webpack-plugin
- create a html file under src (ex template.html) and take care of it when setting up the html plugin
- configure in webpack.config.js
- take care of cashing (add the content hash to the name of the generated file)
- implement auto clean ( the "clean" property in webpack.config)
- run the solution (build & then serve it)

----------------------

6. More build tools
- in webpack.config.js add source-map capability
- install babel as a DEV dependency and set it up as in presentation
- modes: development vs prod (inspect in js files inside dist folder)
- install the bundle analyser and watch for libraries that are slowing your app
- install the plugin for eslinting, configure it and then the airbnb eslint and run the server
- the linting tool will suggest error when runing the dev server=> try to fix them and search for the proposed rules