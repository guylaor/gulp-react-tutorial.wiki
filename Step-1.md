# Step 1 - Creating the project workspace

First lets create the folder structure for our project, we will have a folder called "src" for all our source javascript files. 

`src/`

That's it! 

Now let's run the commands to install gulp and set it up. You will need to have **npm** installed before we can do anything. If you don't have npm - get it here: http://nodejs.org 

So, now run in you command line tool:

`npm init`

Follow the instructions - this part is pretty self explanatory. You are required to give a name and description to your project. 

Once you are done with this step, you will notice a new file in your project folder. This is package.json - This is the file npm uses to handle all the dependencies of your project. 

now run:

`npm install --save-dev gulp`

This will install gulp and add it as a development dependency, which means it will not ship out with your final app, but only be used for development. 

Now create a file in your root directory called gulpfile.js with this content:

      // tiny gulp file

      var gulp = require('gulp'); 

      gulp.task('default', function() {
          return gulp.src('src/*.js')
              .pipe(gulp.dest('build'));
      });


now run the following command and see what happens:

`gulp`

You will discover that gulp created a new folder called "build", and copied the source files into it. This is very basic, but we will build more functionality on top of this. 