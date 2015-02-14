1. In the repository root there is a file called [_FormatterPreferences.xml_](https://github.com/leaobr/CanisMajor/blob/master/FormatterPreferences.xml). 
Import this file into eclipse: The formatting preferences can be found under Java > Code Style > Formatter.

2. In addition to the auto formatter, there are a few additional cleanup actions that can be applied automatically.
These can be set in the preferences under Java > Editor > Save Actions. 
 
   *  	First make sure Format source code (all lines) and Organize imports are both checked.
   * 	Then check the Additional actions option and enable the actions below (only these actions - nothing more).
      * 	Add final modifier to private fields
      * 	Remove unused imports
      *         Remove unused private types
      *         Remove unused private fields
      *         Add missing '@Override' annotations
      *         Add missing '@Override' annotations to implementations of interface methods
      *         Add missing '@Override' annotations to implementations of interface methods
      *         Add missing '@Deprecated' annotations
      * 	Remove unnecessary casts 

3. Include all plug-ins in Java Search: Windows > Preferences > Plug-in Development > Include all plug-ins.