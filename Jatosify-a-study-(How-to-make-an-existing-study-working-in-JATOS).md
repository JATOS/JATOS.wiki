# Jatosify a study - or, how to make an existing study working in JATOS

Often you have already some kind of task / trial / experiment / survey / study running in a browser and you have all its files like HTML, JavaScript and so on. Maybe you wrote it with [jsPsych](http://www.jspsych.org) or got it from [The Experiment Factory](http://expfactory.github.io). And now you want to run it with JATOS too. That's easy.

- create new study with the New Study button
  - folder name
- create new component (choose HTML file name according to your HTML file)
- add jatos.js
- add jatos.onload
- add abort button and event handler
- think about several components, like introduction, training, experiment, feedback form; even consider splitting the experiments into several parts (advantage is if your worker stops in between you already have the result data of the prior parts)

