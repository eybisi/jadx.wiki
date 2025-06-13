## JADX-GUI Key bindings

### File

| Action                   | Shortcut(s)                | Comment |
| :---                     |     :---:                   | :--- |
| Open 	           | <kbd>CTRL</kbd> + <kbd>O</kbd> 	   | |
| Save Project 	   |  	                      | TODO |
| Save Project as ...    |                          | TODO |
| Export Code 	   |<kbd>CTRL</kbd> + <kbd>S</kbd>   |  |
| Export Code as Gradle  |<kbd>CTRL</kbd> + <kbd>E</kbd>  |  |
| Preferences  |<kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>P</kbd>  |  |

### Code navigation

| Action                   | Shortcut(s)                | 
| :---                     |     :---:                   | 
| Go to declaration 	   |<kbd>D</kbd>, Double-Click, <kbd>CTRL</kbd> + Click |
| Find Usage (cross-ref) |<kbd>X</kbd> | 
| Rename 	           |<kbd>N </kbd>	 | 
| Back                     |<kbd>ESC</kbd>, Mouse-Back 	 | 
| Forward                 |<kbd>ALT</kbd> + <kbd>⇨</kbd>, Mouse-Forward | 
| Smali ⇄ Java 	   | <kbd>↹</kbd> (Tab)     | 
| Add a comment 	   | <kbd>;</kbd> 	      | 
| Comments in active tab| <kbd>CTRL</kbd> + <kbd>;</kbd>    | 
| Search comments 	   | <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>;</kbd> 	      | 
| Text search             | <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>F</kbd>    | 
| Find (active tab)       | <kbd>CTRL</kbd> + <kbd>F</kbd>    | 
| Class search            | <kbd>CTRL</kbd> + <kbd>N</kbd>    | 
| Sync with editor        | <kbd>CTRL</kbd> + <kbd>T</kbd>    | 
| Copy as Frida snippet   | <kbd>F</kbd>    | 
| Copy as Xposed snippet  | <kbd>Y</kbd>    | 
| Close tab               | <kbd>CTRL</kbd> + <kbd>W</kbd>, Mouse-Middle-Click    | 

\* Identifiers available for navigation will be highlighted on mouse hover or underlined on <kbd>CTRL</kbd> hold.

\* In `AndroidManifest.xml` class declaration jump is supported only by mouse Double-Click or <kbd>CTRL</kbd> + Click and highlighted on <kbd>CTRL</kbd> hold. Menu and other shortcuts not supported for now.


### Other useful action
- <kbd>CTRL</kbd> + <kbd>C</kbd> in editor will copy highlighted word under caret without selection
- <kbd>CTRL</kbd> + <kbd>C</kbd> in search window will copy selected node string (first column)
- <kbd>CTRL</kbd> + <kbd>+/-</kbd> or <kbd>CTRL</kbd> + <kbd>Mouse Wheel Up/Down</kbd> to change font size