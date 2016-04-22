JATOS' task is basically to set up and care for your server side: where your study scripts and result data are stored.  

Of course, once you've set up the server side, you'll need to deal with the client side: you need to write the HTML files and JavaScripts that will actually display your study. One very good way of doing this is by using [jsPsych](http://www.jspsych.org/).

jsPsych offers a few example studies, some of which we [adapted](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies) for JATOS. 

Here are the necessary changes that you'll have to make in your HTML files if you want to adapt your own jsPsych study so that it can run within (and send the result data to) JATOS. 

1. **Include the jatos.js library in the header**

    Add the following line (making sure that the path is appropriate) to the HTML header `<script src="/assets/javascripts/jatos.js"></script>`


1. **Replace jsPsych's `displayData` function with JATOS' submit data function and wrap it with `jatos.onload`**
    
    jsPsych gets the script running with the following bit of code (normally at the end of the script)
    
        /* start the experiment */
        jsPsych.init({
          experiment_structure: experiment,
          on_finish: function() {
            jsPsych.data.displayData();
          }
        });

    Replace it with this bit of code: 

        jatos.onload(function() {   /* Changed for JATOS [see i.] */
            jsPsych.init({
                experiment_structure: experiment,
                on_finish: function(){
                    var resultJson = JSON.stringify(jsPsych.data.getData()); /* Changed for JATOS [see ii.] */
                    jatos.submitResultData(resultJson, jatos.startNextComponent); /* Changed for JATOS [see iii.] */
                    }
                });
        });


    **Explanation:** 
    1. This line makes sure that the script starts running only once JATOS is done loading in your participants' browser.
    1. Here we used jsPsych's function `getData` to collect the data into a variable and then to 'stringify' it into JSON format. 
    1. This line uses JATOS' function `submitResultData` to send your result to JATOS and asks JATOS to move to the next component, if there is one. (Remember, with JATOS you can split your studies into multiple components displaying instructions, surveys for demographics, reaction time tasks, etc. In jsPsych, all these different parts of a typical study are together in a single HTML file).  
    jsPsych itself doesn't offer any alternatives to store data, so after the study is done, jsPsych uses the function `displayData`, to display the results in JSON format in the participant's browser. In principle, you could ask your participants to copy this page and send it to you via email, but this is not ideal. Instead, by using JATOS you could get the result data sent to your JATOS server and stored in the database. 


1. **One last change if you want to use the 'JSON input data' feature of JATOS (ignore if you don't!)**

    If you want to change your instructions, numbers of trials, stimuli presentation times, etc. via JATOS' JSON input data, then you'll probably have addeed functions from the jatos.js library to your jsPsych-based script. In this case, you'll simply need to make sure that your entire script (or at least the bits of it that depend on the jatos.js library) run only after JATOS is done loading in the browser. 
        
        jatos.onload(function() {
            //[here goes your JavaScript. The code below is just an example]
            /* define welcome message block */
            var welcome_block = {
              type: "text",
              text: jatos.componentJsonInput.text; /* This is what you have defined in your JSON input text box in the JATOS GUI. */
            };

            /* [here goes the rest of JavaScript defining the stimuli] */

            /* [last bit to actually start running the experiment] */
            jsPsych.init({
                experiment_structure: experiment,
                on_finish: function(){
                    var resultJson = JSON.stringify(jsPsych.data.getData());
                    jatos.submitResultData(resultJson, jatos.startNextComponent);
                }
            });

        });    





_jsPsych and JATOS are the perfect couple. They met on a sunny day in Buenos Aires. It wasn't too hot, just one of these nice spring days when everything is fresh and green. They had lunch at the riverside in San Telmo in an old wooden café. From across the street they could hear tango music and every now and then they caught a glimpse of two tango dancers, a woman and a man, between the branches of a tree._