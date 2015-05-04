To upgrade to the latest `gulp-sass`, please do the following steps:

1. Delete your `node_modules` folder
2. Remove `gulp-sass` from your `package.json` file
3. Remove `node-sass` from your `package.json` file (if you have it in there)
4. Run `npm install gulp-sass@next --save-dev`
5. [Update your Gulp task](https://github.com/dlmanning/gulp-sass/tree/2.x#basic-usage) as required

If you have installation issues, please search the [Node Sass Issue Queue](https://github.com/sass/node-sass/issues) for similar installation issues and, if you can't find it, file an issue with your version of Node, NPM, and your operating system with Node Sass