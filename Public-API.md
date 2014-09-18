### Start study
`GET     /publix/:studyId/start`
                           
## End study
`GET     /publix/:studyId/end`   
Query parameters: successful: Boolean ?= true, errorMsg: String ?= null                     

## Get study's data 
`GET     /publix/:studyId/getData`

## Start component                         
`GET     /publix/:studyId/:componentId/start`

## Start next component              
`GET     /publix/:studyId/startNextComponent`

## Get component's data  
`GET     /publix/:studyId/:componentId/getData`            

## Post component's result data
`POST    /publix/:studyId/:componentId/submitResultData`

Response Types: XML, JSON, plainText

## Log an error
`POST    /publix/logError` 