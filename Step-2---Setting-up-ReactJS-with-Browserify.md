**First, run these commands**

`npm install --save-dev browserify `

`npm install --save-dev vinyl-source-stream`

`npm install --save-dev reactify`

and:

`npm install --save react`


Let's go through these and understand what they do. First we install browserify as a dev dependency. What browserify does (http://browserify.org/) is to compile all the ec6 javascript code into ec5 javascript so that browsers can actually run this stuff. 

vinyl-source-stream is required by browserify to get a stream of all the files together (something like that). 

And finally reacitfy transforms all the react jsx syntax into plain javascript. It does the same as the react-tools module that appears on the react website, and allows that to work with browserify.  
 
After that we also include the actual react library, notice that this is not a dev dependency because we will need this in the actual final build. 

**Next, change your gulp file to:**

      // not so tiny gulp file

      var gulp = require('gulp'); 
      var browserify = require('browserify');
      var source = require("vinyl-source-stream");
      var reactify = require('reactify');

      gulp.task('default', function() {
        var b = browserify();
        b.transform(reactify); // use the reactify transform
        b.add('src/main.js');

        return b.bundle()
          .pipe(source('main.js'))
          .pipe(gulp.dest('./build'));
      });

As you can see this is (still) pretty simple. We use browserify to create a bundle, the bundle is made of our source files. It will do all the transformations and compilations and also include our dependencies. If you now you run 

`gulp`

and check the file you get in the build folder, you will see that the entire react.js library is included into that file. 

Now let's actually make something. I created two files in the src folder. 

main.js:

          var React = require('react');
          var TodoApp = require('./hello.js');

and hello.js

        var React = require('react');

        var HelloMessage = React.createClass({
          render: function() {
            return <div>Hello {this.props.name}</div>;
          }
        });

        React.render(<HelloMessage name="John" />, document.body);

also, I made a test file in the root folder called test.html

          <!DOCTYPE html><meta charset="utf-8">
          <html>
            <head>
            <meta http-equiv="content-type" content="text/html; charset=UTF8">

            </head>
            <body>
             
              <script src="build/main.js"></script>
            </body>
          </html>



          </body>

After you created these files, run gulp and open test.html. You should be getting your simple hello world app done in react!

You can see the code in: https://github.com/guylaor/gulp-react-tutorial/tree/master/Step-2