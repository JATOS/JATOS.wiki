JATOS basically cares for the server side: it stores result data, does worker management etc. JATOS doesn't care so much for what happens in the browser itself - your HTML, JavaScript and CSS. Of course you can write this all yourself, but you could also use a framework for this. A very good one is [jsPsych](http://www.jspsych.org/).

In [our example studies](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies) are a couple of jsPsych ones.

Here are the necessary changes if you want to adapt your jsPsych experiment so that it runs within (and send the result data to) JATOS. Additionally you can have a look at [Make Your Existing Code Run in JATOS](Make-Your-Existing-Code-Run-in-JATOS).

## How to turn your jsPsych experiment into a JATOS study

1. Include the `jatos.js` library in the `<head>`
   ```javascript
   <script src="/assets/javascripts/jatos.js"></script>
   ```

    *[Remember](https://github.com/JATOS/JATOS/wiki/Troubleshooting#a-library-included-in-the-html-header-fails-to-load): Any URL or file path in a HTML file should only use '/' as a file path separator - even on Windows systems. 

1. Wrap jsPsych's init call `jsPsych.init` in a `jatos.onload` call
   ```javascript
   jatos.onload(function() {
     jsPsych.init( {
       // ...
     });
   });
   ```
That's all. If you additionally want to send your result data to JATOS read on.

## Send jsPsych's result data back to JATOS

Here we use jsPsych's function `jsPsych.data.getData()` to collect the data into a variable and then 'stringify' the JSON format into a simple string.
Then we use JATOS' function `jatos.submitResultData` to send your result to JATOS and asks JATOS to move to the next component, if there is one.

```javascript
jatos.onload(function() {
  jsPsych.init( {
    // ...
    on_finish: function() {
      var resultJson = JSON.stringify(jsPsych.data.getData());
      jatos.submitResultData(resultJson, jatos.startNextComponent);
    }
  });
});
```

