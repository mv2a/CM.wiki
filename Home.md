# **Development Environment setup:**


Install Maven 3: https://maven.apache.org/download.cgi

Get the latest version of Eclipse **4** here:  http://www.eclipse.org/eclipse4/

1. Once into Eclipse, install the [SWT Designer (WindowBuilder)](http://www.vogella.com/tutorials/EclipseWindowBuilder/article.html)


2. In the repository root there is a file called _FormatterPreferences.xml_. 
Import this file into eclipse: The formatting preferences can be found under Java > Code Style > Formatter.

3. In addition to the auto formatter, there are a few additional cleanup actions that can be applied automatically.
These can be set in the preferences under Java > Editor > Save Actions. 
 
   *  	First make sure Format source code (all lines) and Organise imports are both checked.
   * 	Then check the Additional actions option and enable the actions below (only these actions - nothing more).
      * 	Add final modifier to private fields
      * 	Remove unused imports
      * 	Remove unnecessary casts 

You will need to have at least **JAVA 6** in order to build the Application.
In order to build it over the command line, ensure that maven and java is on the path, then in the root of the repository do a _mvn clean && mvn install_


****And last, read this [short intro](http://eclipsesource.com/blogs/2012/05/10/eclipse-4-final-sprint-part-1-the-e4-application-model/) about the application model before jumping into code**** (ignore the 'Live Editing' part, [bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=441171)) 