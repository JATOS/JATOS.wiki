We'll periodically update JATOS with new features and bug fixes. We recommend you stay up to date with the [latest release](https://github.com/JATOS/JATOS/releases).

After updating, you can easily export / import your study from the old JATOS into the new JATOS installation. This will copy the files and subfolders in your study asset folder (HTML, JavaScript, CSS files) into the new one. 

**What will be transferred:**

1. Files and subfolders in study assets folder
1. All your study and components properties
1. The **properties** of the first (Default) batch

**What will be lost:**

1. **All result data will be lost**
1. All workers in all batches (including Default batch)
1. All batches other than the Default batch

To be absolutely safe you can install the new JATOS version and keep the old one untouched. This way you can switch back if something fails. Just remember that only one JATOS can run at the same time. Always end JATOS before starting another one. This works only if you have the default JATOS with the internal database.