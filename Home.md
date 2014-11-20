The JATOS (Just Another Tool for Online Studies) greatly simplifies the setup of online studies that use [Amazon Mechanical Turk](https://www.mturk.com) (MTurk) as a marketplace to recruit participants. The demands of scientific studies often exceed the possibilities offered by the MTurk alone. JATOS acts as a middleware between the MTurk and your custom-made study, running as an external [HIT](https://www.mturk.com/mturk/help?helpPage=overview#what_is_hit). It’s a GUI-based, easy-to-use web application that manages and delivers your studies and provides easy access to the results.   

### JATOS allows you to...

- Run studies on your own server. This means that you keep complete control over the client side of your participants with your own, tailor-made studies, easily written in HTML/JavaScript/CSS.
- Concentrate on the actual studies, while JATOS will care for the server side.
- Divide your studies into simple, reusable sub tasks (called components). You can jump freely between components, and even loop between them.  
- Make sure that each participant does your study only once.
- Safely store your result data.
- Connect to the MTurk by generating and storing payment confirmation codes. Each code is associated with its study results, so payment can be confirmed based on participants' performance criteria. 

And it's open source and free to use (published under Apache 2 licence).


### JATOS's *GUI* allows you to...

- Do everything within your browser.
- Modify input parameters such as stimuli and timing from the GUI, with no need to modify the study scripts every time.
- Flexibly (one-click) change the order of the components in a study.
- Preview your entire study, or even its individual components.  
- Easily access the study results.

[[images/Screenshot\ from\ 2014-11-19\ 14:27:13.png]]

### How to start

1. [Install JATOS](https://github.com/kristian-lange/MechArg/wiki/Installation)
1. [Try a sample study](https://github.com/kristian-lange/MechArg/wiki/Sample-experiments-and-Gui-use)
1. [Run your study on MTurk](https://github.com/kristian-lange/MechArg/wiki/Connect-to-MTurk)