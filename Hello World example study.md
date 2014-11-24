# Comming soon ... 

1. Click **New Study** in the Home page's Manage box

1. In **Title** field enter '_Hello World Example Study_'. In the **Description** field '_This is a sample study from the MechArg._'. Leave the **JSON data** field empty and click on **Create**.

1. Now you'll see the study's page with its Manage box, its Components, Members, and Workers. If you go on **Edit** in the Manage box, you can always change the properties of your study (title, description and so on).

1. Click on **+** in the Components box. This creates a new component. A study consists of at least one component. A component is something like a sub-task of the study. If you have several components you can jump freely from one to another (forwards or backwards) or even loop between them.

 In the **title** field enter '_My Hello World Component_'. Check the 'Allow participants to reload' checkbox. Put `{ "text":"Hello World!" }` into the **JSON data** field and click **Create**.

1. You now see the component's page. Again, if you click on **Edit** you can change the properties of this component. 

1. Click on **Show**. The **Show** button lets you try out your component right here and now. Unfortunately an error message will appear saying '_Component 1\'s URL field is empty_'. In the MechArg every study, every component, every worker has an unique ID. In this case and since this is your first component the ID is 1. The error message states that we didn't specify an URL in component's properties. We couldn't specify this URL because we didn't create the HTML/JavaScript part of this component that runs in the participants browser.

1. Create HTML/JavaScript

1. Upload HTML/JavaScript to the MechArg server

1. Edit component's URL

1. Show

1. Check Results

1. Go to MTurk Sandbox