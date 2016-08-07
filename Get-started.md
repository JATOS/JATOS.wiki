To get started in 4 steps, we recommend that you:

1. **Download JATOS and [install a local instance](Installation#easy-installation-on-your-local-computer)**

1. **Open JATOS' GUI by going to <a href="http://localhost:9000/" target="_blank">http://localhost:9000/</a> in your browser window**

1. **Download and import an example study**

  1. Download one of the [Example Studies](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies), e.g. the 'Go- / No-Go Task' with jsPsych. Do not unzip the downloaded file. 

  1. Import the study into JATOS: Go to JATOS' GUI in your browser and click on **Import Study** in the header. Choose the .zip file you just downloaded. The imported study should appear in the sidebar on the left.

1. **Explore the GUI**

  In the sidebar click the study to get into the study's page. 

  To do a test run of the entire study, click on **Run** in the toolbar on top of the page.

  If you finished running through the study, you can check the results. 
  * To see whole-study results, click on the **Results** button on the top of the page.
  * To see results from individual components, click on the **Results** buttons on each component's row.

  _Here's a screenshot of a study's results view:_

![GUI screenshot](images/Results Screenshot.png)

## Play around

Maybe you want to play around and change things a little bit:
* You can click on any component's position button and drag it to a new position within the study. 
* Each component has an 'Properties' button. The component's HTML file may read the data in the field 'JSON data'. This is a way to make changes in the details of the code (wording of instructions, stimuli, timing, number of trials, etc) without having to hard-code them into JavaScript. 
* The HTML (including JavaScript) and CSS files will be in the path: `/path_to_my_JATOS/study_assets_root/basic_example_study`. These are the files that specify what each component does, which data are stored, etc. They are the files that actually run your study, so make sure you can locate them.  

_Here's a screenshot of a component's properties view:_
![GUI screenshot](images/Component properties screenshot.png)


 