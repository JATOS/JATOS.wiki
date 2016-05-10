## Make Your Existing Code Run in JATOS - or How To Jatosify a Study

Often you already have some kind of task / trial / experiment / survey / study running in a browser and you have all its files like HTML, JavaScript and so on. Maybe you wrote it with [jsPsych](http://www.jspsych.org) or got it from [The Experiment Factory](http://expfactory.github.io). And now you want to run it with JATOS too. That's easy.

### Create the study in JATOS

1. Create a new study with the '**New Study**' button in JATOS' header. Choose a study title and a folder name. Leave the other fields empty for now and click 'Create. Within your assets root folder (default is `/path_to_my_JATOS/study_assets_root/`) JATOS created a new folder with the name you have given it. 
1. Copy all your files (HTML, JavaScript, ...) in your study folder. 
1. Back in JATOS' GUI, within the newly created study, create a **new component** by clicking 'Components' and then 'New'. Choose a component title and a HTML file name. The HTML file name should be the name of the HTML file you just copied into the study folder.
1. Change all paths to your **study assets** folder: Always use the prefix `/study_assets/` and then the study assets name you specified in your study's properties when you created it.

    * E.g. if you load the CSS file `snake.css` and the study's assets name is `group_snake` use `<link rel="stylesheet" type="text/css" href="/study_assets/group_snake/snake.css" />`
    * Or if you want to load some JavaScript from your local study assets, e.g. the jQuery library, use `<script src="/study_assets/group_snake/libs/jquery-1.11.1.min.js"></script>`

1. Now it's time for a first glimpse: Click the '**Run**' button in either the study's or the component's toolbar. Your experiment should run like it did before without JATOS. Use the browser's developer tools to check for eventually missing files and other occurring errors.

### Edit your HTML and JavaScript

Up to this point JATOS served as a mere provider of your files. Now we want to use a feature of JATOS: We want to store your result data in JATOS' safe database. 

1. Include the **jatos.js** library in your HTML `<head>`

    Add the line `<script src="/assets/javascripts/jatos.js"></script>`

1. Add **`jatos.onload`**

    Every study in JATOS starts with this call. So whatever you want to do in your study it should start there. 
    ```javascript
    jatos.onLoad(function() {
        // initialize and start your JavaScript here
    });
    ```
    E.g. if you want to initialize a jsPsych experiment:
    ```javascript
    jatos.onLoad(function() {
      jsPsych.init( {
        ...
      });
    });
    ```
1. Now to actual send our result data to JATOS we use jatos.js' function **`jatos.submitResultData`**. We can pass this function any data in text format including JSON, CSV or XML.

    E.g. if we want to send a JavaScript object as JSON
    ```javascript
    var resultJson = JSON.stringify(myObject);
    jatos.submitResultData(resultJson, jatos.startNextComponent);
    ```
    Conveniently but optionally `jatos.submitResultData` takes a second parameter which specifies what should be done after the result data got sent. Usually one want to jump to the next component (`jatos.startNextComponent`) or finish the study (`jatos.endStudy`).

    Another example where we use jsPsych: We have to put `jatos.submitResultData` into jsPsych's `on_finish`:
    ```javascript
    jsPsych.init( {
      ...
      on_finish: function(data) {
        // Submit results to JATOS
        var resultJson = JSON.stringify(jsPsych.data.getData());
        jatos.submitResultData(resultJson, jatos.startNextComponent);
      }
    });
    ```

That's about it. Infos about other jatos.js functions and variables you can find in the [reference](jatos.js-Reference). 

### Beyond the basics

* Think about dividing your study into **several components**. You could have separate components e.g. for introduction, training, experiment and feedback. You could even consider splitting the experiments into several parts. One advantage is that if your participant stops in the middle of your study you still have the result data of the first components.
* Use the study's and component's '**JSON input data**'. With them you have a way to change variables of your code directly through JATOS' GUI, which might come handy if someone isn't good in JavaScript.
* You can add a **quit button** to your study to allow the participant to [abort at any time](Data-Privacy-and-Ethics#things-you-should-consider-in-your-studies). 
