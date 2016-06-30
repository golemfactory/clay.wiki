# How to start testing 

Follow installation instruction from [[this site|https://github.com/imapp-pl/golem/wiki/Installation#running-from-package]]

# What can you test 

 Try to render something - add a random Blender or Luxrender tasks with reasonable parameters and see if it's working. To add a new task: 
   1. Click `New Task`
   2. Set path to .blend file in `Main scene file`. You can click `...` to choose file from your machine. 
   3. Set `Output format` and `Output file`. You can click `...` to define path to a new file on your machine. 
   4. Experiment with other options. Keep in mind that if set too short timeout than the task won't be finish in time. Also if you set `max price` too low people may not want to render it. 
   5. When you're ready click `Test task` and wait until the test is finished. 
   6. If test was successful you can click `Start task`. 
   7. Click `Tasks` on the right side of the app and click `Start task` there. 
   8. Wait for the results.

# What kind of comments do we expect?

1. "[ERR]" Information about errors and bugs
   - Did you encounter any problems? 
   - Did any errors occurs?
   - Did application crashes or stop working? 
2. "[UX]" Opinions about user experience
   - Are some elements of the interface unintuitive or inconvenient? 
   - Is application behaving as you expected? 
3. "[FUNC]" Suggestions about functionalities
   - Which core functionalities is the app lacking? 
   - What would you add? 

# How can you send us your comments? 
Add a new issue to the repository or write a comment on slack. Add an annotation"[BUG]", "[UX]" or "[FUNC]" (see description above). If you add information about error, please append as much information as possible, try to add screenshots and put your logs [[in the directory|https://drive.google.com/folderview?id=0B8jXV0W-_NcWVFM0RU9XWlI4Q2M&usp=drive_web#list]]. Check directory description, to see how you should name your files. Your log will be created in your golem directory and named `golem_machinename.log`

# Logging
[[Here|Logging]] you can find additional informatio about logs and logging. 