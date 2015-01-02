JATOS makes it easy to import and export studies. To get started, you can download and import our basic example study. 

1. Download the [example study](examples/example_study.zip). Don't unzip this file. 

1. Import the zip file into JATOS. To do this, go to JATOS in your browser and click on 'Import Study' in the header. Simply navigate to and select the .zip file you just downloaded.

**Hint**: If you try to import a study for which a subfolder within the studies folder exists, JATOS will show an warning message. All you have to do is to delete the subfolder for this specific study from the studies folder (but check that you really don't need it any more). You should then be able to import the new study.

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

