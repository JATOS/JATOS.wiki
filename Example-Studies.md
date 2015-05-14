JATOS makes it easy to import and export studies. To get started, you can download and import our basic example study. 

1. Download the [Basic example study](examples/basic_example_study.zip). Don't unzip this file. 

1. Import the zip file into JATOS. To do this, go to JATOS in your browser and click on 'Import Study' in the header. Simply navigate to and select the .zip file you just downloaded.

**Hint**: JATOS will not allow you to import a study if its filename matches the name of a subfolder already included in the assets root folder. All you have to do is delete or rename one of your studies to prevent the name conflict. (Be careful with study renaming though!) You should then be able to import the new study.


## Explore JATOS

At this point you can explore JATOS and its features. 

In the sidebar click on 'Basic Example Study' to get into the study's page. 

To do a test run of the entire study, click on 'Show'.

If you finished running through one or all components of the study, you can check the results. To see whole-study results, click on the 'Results' button on the top of the page. To see results from individual components, click on the 'Results' buttons on each component's row.

_Here's a screenshot of a study's results view:_

![GUI screenshot](https://github.com/JATOS/JATOS/wiki/images/Screen Shot 2015-04-27 at 16.19.27.png)


## Play around

Maybe you want to play around and change things a little bit:
* You can click on any component's position button and drag it to a new position within the study. 
* Each component has an 'Properties' button. The component's HTML file may read the data in the field 'JSON data'. This is a way to make changes in the details of the code (wording of instructions, stimuli, timing, number of trials, etc) without having to hard-code them into JavaScript. 
* The HTML (including JavaScript) and CSS files will be in the path: `/path_to_JATOS/study_assets_root/basic_example_study`. These are the files that specify what each component does, which data are stored, etc. They are the files that actually run your study, so make sure you can locate them.  

_Here's a screenshot of a component's properties view:_
![GUI screenshot](https://github.com/JATOS/JATOS/wiki/images/Screen Shot 2015-04-27 at 16.27.05.png)


## jsPsych Example Study

We used the excellent jsPsych library ([www.jspsych.org](http://www.jspsych.org/)) to build a JATOS study. This illustrates the compatibility between JATOS (who takes care of setting up the server side) and other useful toolboxes like jsPsych (who help with the client side).
* [Download jsPsych Example Study](examples/jspsych_example.zip)

## jQuery UI Example Study

With [jQuery UI](https://jqueryui.com/) it's quite simple to add a couple of user interface elements (e.g. date picker, sortable list) to your study. To show some of its possibilities we did an [jQuery UI Example Study](examples/jquery_ui_example_study.zip).

* [Hello World Example Study](examples/hello_world.zip)