Before you do direct calls to the public API have a look at [jatos.js](jatos.js). jatos.js provides an convenient way to use the public API. 

* GET     /publix/:studyId/start
* GET     /publix/:studyId/end?successful: Boolean ?= true, errorMsg: String ?= null
* GET     /publix/:studyId/abort?message: String ?= null
* GET     /publix/:studyId/getData
* GET     /publix/:studyId/:componentId/start
* GET     /publix/:studyId/:componentId/end?successful: Boolean ?= true, errorMsg: String ?= null
* GET     /publix/:studyId/startComponent?position: Integer
* GET     /publix/:studyId/startNextComponent
* GET     /publix/:studyId/:componentId/getData
* POST    /publix/:studyId/:componentId/submitResultData
* POST    /publix/:studyId/:componentId/logError