# Connect to AEM
![Connection tab](https://raw.githubusercontent.com/badvision/curly/master/doc/images/connection-tab.png)

When you start Curly the Connection tab will be open with empty fields prompting you to enter correct connection details to proceed.  Once you have filled in the fields and the AEM connection is confirmed, the tab will change from red to green and a success message is presented.

![Connection successful](https://raw.githubusercontent.com/badvision/curly/master/doc/images/connected.png)

If you need to diagnose any connection issues, brief error messages are provided in the UI but opening the program from the command-line method (described in the "How to Start Curly" page) will allow you access to more detailed application log messages.

# Defining actions
![Actions tab](https://raw.githubusercontent.com/badvision/curly/master/doc/images/actions-tab-blank.png)

The next tab allows you to add one or more actions, where each action corresponds to one unique HTTP request.  Click "Add Action..." to get started.

![Action editor](https://raw.githubusercontent.com/badvision/curly/master/doc/images/action-editor.png)

The action editor dialog allows you to select from many pre-defined actions or add your own from scratch.  The name is shown elsewhere in the user interface (and reporting) so it's important you adjust the name to be as descriptive but brief as possible.  The description field is for your convenience and only appears in this screen and on the actions tab if you hover over an action for a few seconds (as a tooltip).

## Variables
Action variables are defined within ${...} closures.  You can name the variables anything you want (even spaces are allowed!) If you define your variable as ${myVar|value} then a pre-defined value will be offered in the action screen later for you.  This is probably more important to note for the existing actions, but these pre-defined values can serve as example values if you're unsure how the variables are supposed to be specified.

Variables are NOT UNIQUE per each action. If you need to specify different variable values for various actions then you must provide unique variable names for each.  On the other hand, if you want to pass the same value to multiple actions then you can use the same variable name and this will conveniently abide your request.

## Example: Add a node and activate
In this example two actions were added, but I had to change the variable names to match.  Activating a node generally requires a node path, but the create node task requires a parent path and node name.  In order to use the same variables for both actions, I changed the activation command to use ${jcr node}/${node name} instead of the original ${node path}.  Now the same node can be created and then activated without having to specify the path in two different ways.

![Multiple actions](https://raw.githubusercontent.com/badvision/curly/master/doc/images/multiple-actions.png)

## Running a single set of actions
At the bottom of the actions tab, parameter fields are generated for each unique variable.  You can fill in all of these values and click "Go!" to run the desired actions.  This is useful for quick tasks, but there are cases you will want to run actions multiple times with different values.  For this there is a separate batch mode, described in the next section.

## Other action editing features
Actions can be deleted by selecting one or more actions and clicking the "Remove Selected" button.  Also, actions can be rearranged using the mouse to drag and drop actions into the new desired order.


