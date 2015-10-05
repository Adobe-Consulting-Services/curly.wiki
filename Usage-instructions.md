# Building from source
Curly is structured as a maven project and also provides additional support files for Netbeans users.  You may either import the project to the IDE of your choice or you can also build from command-line if you have Maven 3+ and Java 8+ installed already.

From the command line, change to the base path of the project folder and type: _mvn install_

## Recommendations for Mac users
If you are not set up to build Maven projects from the command line but would like to, consider using [Homebrew](http://brew.sh/) to install Maven and its dependencies.  After installing Java 8 and Homebrew, you can also install "jenv" to provide more convenient control over necessary environment variables such as JAVA_HOME.

# Starting the program
Navigate to the executable either in the extracted download folder or in the _/target/jfx/app_ folder of the project folder if you've built using Maven.  If Java 8 is installed as your default Java version you can double-click on the Curly-1.0-SNAPSHOT-jfx.jar file to launch the application or use _java -jar Curly-1.0-SNAPSHOT-jfx.jar_ from the command-line.  If Java 8 is not your default then you will need to update your path and JAVA_HOME variables before launching the program or it will not start at all.  Again, consider using "jenv" for this because it simplifies things a bit if you have multiple JVM versions.

# Getting connected with Curly
![Connection tab](https://raw.githubusercontent.com/badvision/curly/master/doc/images/connection-tab.png)

When you start Curly the Connection tab will be open with empty fields prompting you to enter correct connection details to proceed.  Once you have filled in the fields and the AEM connection is confirmed, the tab will change from red to green and a success message is presented.

![Connection successful](https://raw.githubusercontent.com/badvision/curly/master/doc/images/connected.png)

If you need to diagnose any connection issues, brief error messages are provided in the UI but opening the program from the command-line method (described above) will allow you access to more detailed application log messages.

# Defining actions
![Actions tab](https://raw.githubusercontent.com/badvision/curly/master/doc/images/actions-tab-blank.png)

The next tab allows you to add one or more actions, where each action corresponds to one unique HTTP request.  Click "Add Action..." to get started.

![Action editor](https://raw.githubusercontent.com/badvision/curly/master/doc/images/action-editor.png)

The action editor dialog allows you to select from many pre-defined actions or add your own from scratch.  The name is shown elsewhere in the user interface (and reporting) so it's important you adjust the name to be as descriptive but brief as possible.  The description field is for your convenience and only appears in this screen and on the actions tab if you hover over an action for a few seconds (as a tooltip).

## Variables
Action variables are defined within ${...} closures.  You can name the variables anything you want (even spaces are allowed!) If you define your variable as ${myVar|value} then a pre-defined value will be offered in the action screen later for you.  This is probably more important to note for the existing actions, but these pre-defined values can serve as example values if you're unsure how the variables are supposed to be specified.

Variables are NOT UNIQUE per each action. If you need to specify different variable values for various actions then you must provide unique variable names for each.  On the other hand, if you want to pass the same value to multiple actions then you can use the same variable name and this will conveniently abide your request.



