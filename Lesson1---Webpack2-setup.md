## Lesson1 - Webpack2 configuration

The goal of this lesson is to create an initial Webpack 2 setup using webpack-dev-server.
#### 1. Requirements
- Install Node. The best way to install Node is using the Node Version Manger (NVM) and install the latest Version of Node. This gives the most flexibility and you can easily install a new version of node.
- Create an empty project directory or clone the following repo and checkout the tag 'lesson1-start'. For each lesson there will be a tag defined, so can easily skip lessons and just do a specific lesson.
```
git clone https://github.com/han123/react-tutorial.git
git checkout tags/lesson1-start
```

#### 2. Init project & install packages
Init your node project and create a package.json file.
```
cd react-tutorial
npm init -y
```

#### 2.1 Install Webpack

```
npm i —save-dev webpack@2 webpack-dev-server@2
```

#### 2.2 Install Babel
```
	npm i —save-dev babel-core babel-loader
	npm i —save-dev babel-preset-es2015 babel-preset-stage-0
```

#### 3. Configuring Webpack 2

```
touch webpack.config.js
```

```javascript
//webpack.config.js

  const webpack = require('webpack');
  const path = require('path');
  module.exports = {
    context: path.resolve(__dirname, ‚'./src'
    entry: {
      app: './app.js',
    },
    output: {
      filename: 'bundle.js', 
      path: path.resolve(__dirname, ‚'./dist/'),
      publicPath: '/public',
    },
    devServer: {
      contentBase: path.resolve(__dirname, './src'),
    },
   };
```

#### 5. Create the Application entry file
```
mkdir public
```
```
mkdir src
touch src/app.js
```
```javascript
//src/app.js
  console.log('Hello World');
```


#### 6. Index.html
```
touch public/index.html
```

```html
//public/index.html
  <html>
  <head>
    <title>Share your journey</title>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
	  <title>Share your Journey</title>
  </head>
  <body>
    <script src="/public/bundle.js"></script>
  </body>
</html>
```


#### 7. Package json
```
//package.json
  ...
  "scripts": {
    "dev": "./node_modules/webpack-dev-server/bin/webpack-dev-server.js"
  }
  ...
```
#### 9. Start webpack dev-server
```
   npm run dev
```


#### Further Links:
http://es6-features.org

http://babeljs.io/docs/plugins/

https://blog.madewithenvy.com/getting-started-with-webpack-2-ed2b86c68783

https://webpack.github.io/docs/configuration.html
