JATOS basically cares for the server side: it stores result data, does worker management etc. JATOS doesn't care so much for what happens in the browser itself - your HTML, JavaScript and CSS. Of course you can write this all yourself, but you could also use a framework for this. A very good one is [jsPsych](http://www.jspsych.org/).

In [our example studies](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies) are a couple of jsPsych ones.

## How to turn your jsPsych script into a JATOS study

1. Include the `jatos.js` library in the `<head>`
   ```javascript
   <script src="/assets/javascripts/jatos.js"></script>
   ```

1. Wrap jsPsych's init call `jsPsych.init` in a `jatos.onload` call
   ```javascript
   jatos.onload(function() {
     jsPsych.init( {
       // ...
     });
   });
   ```