How to build SportsNewTabPage:

1. Clone repo
 * create an empty `./Chrome/src/` directory (didn't want to force git to commit an empty dir)

2. Install npm (I like to use homebrew, but there are many options)

3. Install Handlebars.js precompiler (`npm install handlebars -g`)

4. Install gulp.js (`npm install -g gulp`) // now using gulp 4 
 * `npm install gulpjs/gulp-cli -g`
 * `npm install gulpjs/gulp#4.0 --save-dev`

5. Default `gulp` command will build to a usable version. Go through [`gulpfile.js`](https://github.com/OneiricArts/CustomizeNewTab/blob/master/gulpfile.js) to see which command you need for which type of build (compressed, firefox, etc.) and then run `gulp <command>`in the root directory of the project (where `gulpfile.js` is located)

Note: all npm packages needed are included in repo.