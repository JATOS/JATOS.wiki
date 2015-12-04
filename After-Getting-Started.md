So, now you've installed JATOS and tried out all the examples studies. What now?

### Create a new study ###
There are two ways to create a new study. First you can create a new one from scratch by pressing the 'New Study' button in the header of each JATOS page. Then edit the study properties and add new components one after one.

The second possibility is to take an existing study as a prototype and change it bit by bit. This might be easier in the beginning because you don't have to write everything from the scratch but can just tweak things here and there. Just import an existing study (maybe one from the study examples) and clone it (the clone button is on the study page, in the study bar, hidden under 'More'.

### Write your own studies in JavaScript
The most difficult part -though it's still easy!- is to learn to write your own study component scripts, using HTML, CSS and JavaScripts. 

Check out the [[Mandatory lines in your components' HTML]] page to know what you absolutely must include in your scripts in order to let JATOS see them. Also check out the [[jatos.js]] library, that contains a set of very useful functions that you have to use to communicate with jatos (to e.g. submit and receive data).
  
If you are a newbie to HTML/JavaScript programming, there are LOADS of free and excellent tutorials online. Like [this one from the Kahn Academy](https://www.khanacademy.org/computing/computer-programming) or more searchable tutorials like the simple ones from the [w3 schools](http://www.w3schools.com/). In addition, [StackOverflow](http://stackoverflow.com/questions/tagged/html) is the best place to solve the problems that hundreds of others have encountered before.  

### Decide how you're going to recruit your workers and generate the links
Once you have your study running and have it on a server instance, you'll need to get your workers to access your study. Different types of workers might be allowed to run your study. You could, but you don't have to, recruit your workers [using MTurk](https://github.com/JATOS/JATOS/wiki/Connect-to-Mechanical-Turk). You could also generate direct links that you could send to different workers that will be able to [access your study](https://github.com/JATOS/JATOS/wiki/Run-your-study-(Worker-types)). 

### Analyse your data
Once you have collected all your data, export it on to text files. If you used the JSON format (which is handy - but any other text is fine too) you can analyse your data using this nice [JSON parser for Matlab and Octave](http://iso2mesh.sourceforge.net/cgi-bin/index.cgi?jsonlab) or the [JSON parser for R](http://cran.r-project.org/web/packages/jsonlite/index.html).