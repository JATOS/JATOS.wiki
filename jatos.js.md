jatos.js is a small JavaScript library that conveniently wraps calls to [JATOS' public API](Public-API). Ideally you don't have to use the public API at all.

### IDs and data

**jatos.js provides easy access to IDs**
* `jatos.studyId`
* `jatos.componentId`
* `jatos.workerId`
* `jatos.studyResultId`
* `jatos.componentResultId`

**jatos.js provides easy access to your study's data or your component's data inclusive their JSON data**
* `jatos.studyData`
* `jatos.studyJsonData`
* `jatos.componentData`
* `jatos.componentJsonData`

### Functions

**`jatos.onLoad(callback)`**

Defines callback function that is to be called when jatos.js is finished its initialisation.

**`jatos.onError(callback)`**

**`jatos.submitResultData(resultData, success, error)`**

**`jatos.startComponent(nextComponentId, queryString)`**

**`jatos.startNextComponent(queryString)`**

**`jatos.endComponent(successful, errorMsg, success, error)`**

**`jatos.abortStudyAjax(message, success, error)`**

**`jatos.abortStudy(message)`**

**`jatos.endStudyAjax(successful, errorMsg, success, error)`**

**`jatos.endStudy(successful, errorMsg)`**

**`jatos.logError(logErrorMsg)`**

**`jatos.addJatosIds(obj)`**