# How to start testing 

Follow installation instructions from [[this site|https://github.com/imapp-pl/golem/wiki/Installation#running-from-package]]

# What can you test 
## First steps
After you successfully installed the Golem App, you will be prompted to enter your node name. You can change it later so don't worry much about it, but you have to set it to a non-empty string.

Now you should see something similar to img1.

The icons on the left are the main app menu. White area in the center is where your tasks will appear when you add some, on the right there is a bunch of information about a specific task when you select it.

## Settings
Click "Preferences" on the left. The three tabs in the top of the window are different settings groups. Let's start with the "General" tab:
   1. "Seed address" and "Seed port" are data you need to provide if you want to connect to a specific computer, i.e. your second PC. By default Golem on start connects to one of our computers to enter the network, so you usually don't need to change anything here.
   2. "Node name" is the name you were asked to type on the first start, here is where you can change it.

Click the "Show more" button on the bottom to display more (mostly highly advanced) options. The default values are reasonable and should be OK, so if you don't want to change them there is no need to do so, however we encourage you to experiment with them. Like most of the UI elements, the properties' names have tooltips - they should give you an idea on what are the meanings of them.

Now click the "Provider" tab. In general, these are options controlling the proccess of choosing and computing other Golems' tasks. You can set here your financial expectations, maximal resource size, maximal RAM usage and number of processor cores to use. Again, the default values should be fine.

The main functionality of the Golem app is computing tasks (both as a requestor and provider). 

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