Following Amazon Mechanical Turk’s terminology, a worker in JATOS is a person who runs a study. Different worker types access a study in different ways. For example, some workers can access the same study multiple times, whereas others can do it only once. There's also the special worker type _Jatos_ that is used each time a researcher tries her study by pressing the study's or component's _Run_ button. Before we describe the different worker types, we'd like to point out some general things:

**The same worker can do the same study at the same time only once**

Common to all worker types is that the same worker can do the same study at the same time only once. If the same worker tries to start a second study while a first study is unfinished, the first study will be automatically finished with an error. Additionally it depends on the worker type (single or multiple), whether it is allowed to do a study several times. It's no problem to start a different study with the same worker at the same time.

**You can explicity allow -or forbid- different worker types to access your study**

For convenience and security reasons, you can define (in the study Porperties) which worker types are allowed to run each study. Make sure that you have enabled the appropriate worker types before sending out links to your study, or posting it in MTurk! 
By default, new studies allow Jatos workers, Personal workers with multiple runs (Personal Multiple) and General workers with single runs (General Single). 

_In the very bottom of this image you'll see the tickboxes where you can set the worker types allowed for your study:_
![GUI Screenshot](https://github.com/JATOS/JATOS/wiki/images/Screen Shot 2015-04-27 at 16.22.47.png)

**You can generate links to distribute amongst your workers**

For all worker types (Except _Jatos_ and _MTurk_) you'll need to generate links to distribute amongst your workers, which they can folow to run your study. You can do this by going to the _External Runs_ button on the corresponding Study Toolbar.
 
_Here's where you would generate the links to each worker (described below):_
<img style="border:3px solid black;" src="https://github.com/JATOS/JATOS/wiki/images/Screen Shot 2015-04-24 at 13.07.33.png" width="550">

### Jatos Worker
If you run a study (or any of its components individually) by clicking on the _Run_ buttons from within JATOS, you will be assigned a Jatos worker ID. Jatos workers are typically researchers that are setting up trying out their own studies. Each JATOS user (i.e., anybody with a JATOS login) will be assigned their own Jatos worker ID, and all their results will be associated with the same ID.  
**Jatos workers can run any study as many times as they want.**

### MTurk Worker
MTurk workers access a study through Amazon's Mechanical Turk. They each have an associated JATOS ID, which is in turn associated with an MTurk Worker ID. The MTurk Worker ID is always the same for the same person, so if the same worker does two of your studies, the results in the two studies will be associated with the same MTurk ID, and therefore with the same JATOS worker ID. This means that you could in principle put together data from different studies, without your workers being aware of this. For this reason, we recommend that you delete your data from your database as soon as you finish a study. This way, if the same MTurk worker takes part in a different study, they will get a new JATOS worker ID, and you will not be able to automatically link their data between different studies. See our [[Data privacy]] page for more details on this.  
**MTurk workers can access a study only once.**

### Personal Multiple Worker (personal with multiple access)
These are external workers that access a study by following a _Personal Multiple Run_ link (you can create this link by clicking on the _External Runs_ button on the Study toolbar).
You would typically use these links to distribute amongst your pilot workers. Each link is personalized, i.e., you provide an ID (some pseudonym or ID) when creating it. This ID will be associated with the JATOS Worker ID and this worker's results.  
**Personal Multiple Workers can run a study as many times as they want.**

_Here's how creating a personalized link looks like:_
![GUI Screenshot](https://github.com/JATOS/JATOS/wiki/images/Screen Shot 2015-04-27 at 16.24.17.png)

![GUI Screenshot](https://github.com/JATOS/JATOS/wiki/images/Screen Shot 2015-04-27 at 16.24.28.png)

### Personal Single Worker (personal with single access)
These are external workers that access a study by following a _Personal Single Run_ link (you can create this link by clicking on the _External Runs_ button on the Study toolbar).
You would typically use these links to distribute amongst workers that you contact individually. Each link is personalized, i.e., you provide an ID (some pseudonym or ID) when creating it. This ID will be associated with the JATOS Worker ID and this worker's results. 
Personalized links with single access are useful in small studies, where it's feasible to contact each worker individually, and (e.g.) you want to be able to pair up several results (either from the same or different studies) in a longitudinal design.  
**Personal Single Workers can run a study only once.**

### General Single Worker (general with single access)
These are external workers that access a study by following a _General Single Run_ link (you can create this link by clicking on the _External Runs_ button on the Study toolbar).
You would typically use these links to distribute in a mailing list or posting it in a public website. It is essentially useful for cases where you want to collect data from a large numbers of workers. Each new worker accessing the study will be assigned a new JATOS Worker ID. 
Keep in mind, however, that JATOS checks the browser's cookies to decide whether a worker has already accessed a study. If a worker uses a different computer, a new browser, or simply deletes their browser's cookies, then JATOS will assume that it's a new worker.  
**General Single Workers can run a study only once.**