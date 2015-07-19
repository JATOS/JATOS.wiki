jatos.js is a small JavaScript library that helps you communicating with your JATOS server (in more technical terms: it conveniently wraps calls to JATOS' public API).

Two [bits of code](https://github.com/JATOS/JATOS/wiki/Mandatory-lines-in-your-components%27-HTML) are mandatory in all your components' HTML files. One of them is the following line in the head section:
`<script src="/assets/javascripts/jatos.js"></script>`
which includes the jatos.js library into your HTML file. 

All variables or calls to jatos.js start with `jatos.`. For example, if you want to get the study's ID you can use `jatos.studyId`. If you want to submit some result data of your component back to your JATOS server you can call `jatos.submitResultData(resultData)`, where resultData is a JavaScript data object.

Below we list and describe some of the variables and functions included in the jatos.js library:

## Variables

### IDs

You can call any of these variables below at any point in your HTML file after `jatos.onload()` is done. JATOS automatically sets these variables with the corresponding values if you included the `jatos.onLoad()` callback function at the beginning of your JavaScript.
  
* `jatos.studyId`
* `jatos.componentId`
* `jatos.workerId`
* `jatos.studyResultId`
* `jatos.componentResultId`

There's a convenient function that adds all these IDs to a given object. See function `jatos.addJatosIds(obj)` below.

### Study's and component's properties

Access to your study's and component's properties. The JSON input of your study or component are in separate variables called `studyJsonInput` and `componentJsonInput`.

* `jatos.studyProperties` - All the properties you entered for this study.
  * `jatos.studyProperties.title` - Study's title
  * `jatos.studyProperties.description` - Study's description
  * `jatos.studyProperties.locked` - Whether the study is locked or not
  * `jatos.studyProperties.dirName` - Study's dir name in the file system
* `jatos.studyJsonInput` - The JSON input you entered in the study's properties. 
* `jatos.componentProperties` - All the properties you entered for this component.
  * `jatos.componentProperties.title` - Component's title
  * `jatos.componentProperties.htmlFilePath` - Path to Component's HTML file
  * `jatos.componentProperties.reloadable` - Whether it's reloadable
* `jatos.componentJsonInput` - The JSON input you entered in the component's properties.
* `jatos.componentList` -  A minimal list of all components of this study. For each component it has the title, ID, whether it is active, whether it is reloadable. 

### Study's session data

The session data can be accessed and modified by every component of a study. It's a very convenient way to share data between different components. However, remember that the session data will be deleted after the study is finished!. 

* `jatos.studySessionData`

## Functions

**`jatos.onLoad(callback)`**

Defines callback function that is to be called when jatos.js has finished its initialisation.
***

**`jatos.onError(callback)`**

Defines callback function that is to be called in case jatos.js produces an error.
***

**`jatos.submitResultData(resultData, success, error)`**

Posts resultData back to the JATOS server.
* param {Object} resultData - String to be submitted
* param {optional Function} success - Function to be called in case of successful submit
* param {optional Function} error - Function to be called in case of error

***

**`jatos.setStudySessionData(sessionData, complete)`**

Posts study session data back to the JATOS server. This function is called automatically by all functions that start a new component, so it shouldn't be necessary to call it manually.
 * param {Object} sessionData - Object to be submitted
 * param {optional Function} complete - Function to be called after this function is finished

***

**`jatos.startComponent(componentId, queryString)`**

Starts the component with the given ID. You can pass on information to the next component by adding a query string.
* param {Object} componentId - ID of the component to start
* param {optional Object} queryString - Query string without the initial '?' that should be added to the URL

***

**`jatos.startComponentByPos(componentPos, queryString)`**

Starts the component with the given position (# of component within study). You can pass on information to the next component by adding a query string.
* param {Object} componentPos - Position of the component to start
* param {optional Object} queryString - Query string without the initial '?' that should be added to the URL

***

**`jatos.startNextComponent(queryString)`**

Starts the next component of this study. The next component is the one with position + 1. You can pass on information to the next component by adding a query string.
* param {optional Object} queryString - Query string without the initial '?' that should be added to the URL

***

**`jatos.endComponent(successful, errorMsg, success, error)`**

Finishes component. Usually this is not necessary because the last component is automatically finished if the new component is started. Nevertheless it's useful to explicitly tell about a FAIL and submit an error message. Finishing the component doesn't finish the study.
* param {optional Boolean} successful - 'true' if study should finish successful and the participant should get the confirmation code - 'false' otherwise.
* param {optional String} errorMsg - Error message that should be logged.
* param {optional Function} success - Function to be called in case of successful submit
* param {optional Function} error - Function to be called in case of error

***

**`jatos.abortStudyAjax(message, success, error)`**

Aborts study. All previously submitted data will be deleted.
* param {optional String} message - Message that should be logged
* param {optional Function} success - Function to be called in case of successful submit
* param {optional Function} error - Function to be called in case of error

***

**`jatos.abortStudy(message)`**

Aborts study. All previously submitted data will be deleted.
* param {optional String} message - Message that should be logged

***

**`jatos.endStudyAjax(successful, errorMsg, success, error)`**

Ends study with an Ajax call.
* param {optional Boolean} successful - 'true' if study should finish successful and the participant should get the confirmation code - 'false' otherwise.
* param {optional String} errorMsg - Error message that should be logged.
* param {optional Function} success - Function to be called in case of successful submit
* param {optional Function} error - Function to be called in case of error

***

**`jatos.endStudy(successful, errorMsg)`**

Ends study.
* param {optional Boolean} successful - 'true' if study should finish successful and the participant should get the confirmation code - 'false' otherwise.
* param {optional String} errorMsg - Error message that should be logged.

***

**`jatos.logError(logErrorMsg)`**

Logs an error within the JATOS.
* param {String} logErrorMsg - The messages to be logged

***

**`jatos.addJatosIds(obj)`**

Convenience function that adds all JATOS IDs (study ID, component ID, worker ID, study result ID, component result ID) to the given object.
* param {Object} obj - Object to which the IDs will be added