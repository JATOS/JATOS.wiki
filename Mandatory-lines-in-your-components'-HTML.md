The best way to write an HTML/JavaScript file that runs with JATOS is to use one of the HTML files from the [Basic example study](https://github.com/JATOS/JATOS/wiki/Example-Studies) as a starting point.

Here are the absolute basics that any component HTML file MUST have in order to correctly run with JATOS

* A link to the jatos.js library in the head section

    ```
    <html>
     <head>
      <script src="/assets/javascripts/jatos.js"></script>
     </head>
    </html>   
    ```
* A callback function that will execute after a component has finished loading

    ```    
    <script>
     jatos.onLoad();
    </script>   
    ```

* The code above is valid, but your component will do nothing after being loaded, which is probably not what you want. Typically, you would define the function that would get your JavaScript going after component load. Something like this, for example:

    ```
    <script>
     jatos.onLoad(function() {
      startComponent();
     });
    </script> 
    ```

Where `startComponent()` is a function that you defined somewhere in your JavaScript and displays the stimuli that you want to show. 

