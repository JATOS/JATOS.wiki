JATOS makes it easy to import and export studies. To get started, you can download and import our basic example study. 

![](images/Screen Shot 2014-09-26 at 17.06.17.png)
![](images/Screen Shot 2014-09-26 at 17.31.00.png)
![](images/Screenshot_from_2014-11-19.png)

1. Download the [Basic example study](examples/example_study.zip). Don't unzip this file. 

1. Import the zip file into JATOS. To do this, go to JATOS in your browser and click on 'Import Study' in the header. Simply navigate to and select the .zip file you just downloaded.

**Hint**: JATOS will not allow you to import a study if its filename matches the name of a subfolder already included in the study assets folder. All you have to do is delete or rename one of your studies to prevent the name conflict. (Be careful with study renaming though!) You should then be able to import the new study.


## Explore JATOS

At this point you can explore JATOS and its features. 

In the sidebar click on 'Example Study' to get into the study's page. 

To do a test run of the entire study, click on 'Show'.

If you finished running through one or all components of the study, you can check the results. To see whole-study results, click on the 'Results' button in the top of the page. To see results from individual components, click on the 'Results' buttons in each component's row.

## Play around

Maybe you want to play around and change things a little bit:
* Each component has two little arrows on the left. You can use them to change the relative position of the component within the study. 
* Each component has an 'Properties' button. The component's HTML file may read the data in the field 'JSON data'. This is a way to make changes in the details of the code (wording of instructions, stimuli, timing, number of trials, etc) without having to hard-code them into JavaScript. 
* The actual HTML (including JavaScript) and CSS files will be in the path: `/path_to_JATOS/studies/example_study`

## Other example studies

We used the excellent JavaScripts written using the jsPsych library (available <a href="http://www.jspsych.org/">here</a>)  to build a JATOS study. This illustrates the compatibility between JATOS (who takes care of setting the server side) and other useful toolboxes like jsPsych (who helps with the client side). You can download the combined jsPsych-JATOS example study here:
* [jsPsych Example Study](examples/jspsych_example.zip)

