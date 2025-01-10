## This is basically the help in the main function in the module, but reformatted to look better here:

### SYNOPSIS  
  This script is a bridge between PowerShell and the AppleScript Choose Folder UI primitive. It allows the use of the standard macOS Choose File dialog inside a PowerShell script and returns a string array of POSIX-Compliant file paths. Yes the syntax is very similar to Get-ChooseFile. If you look at the AppleScript commands I'm using for this module and Get-ChooseFile, you'll see the same similarity.  
### DESCRIPTION  
This module takes advantage of piping commands to /usr/bin/osascript to allow PowerShell to use AppleScript's Choose File function,(https://developer.apple.com/library/archive/documentation/LanguagesUtilities/Conceptual/MacAutomationScriptingGuide/PromptforaFileorFolder.html for more details) As with some of the other modules in this series, this attempts to plug a hole in PowerShell on macOS by allowing access to things that are useful in a GUI, like user input, or choosing a folder/folders.  

This module takes advantage of osascript's ability to run AppleScript from the Unix shell environment. There are a number of parameters you can use with this to customize the dialog. There is no required parameter, so just running Get-ChooseFolder will give you a basic Choose File dialog.  

"Normally", there's one error that is thrown by design: if you hit "Cancel" in the choose file dialog, the script will return userCancelError. It's not returned as an *error* but as a string because it's not an error per se. The user hitting cancel is a viable correct option, so returning userCancelError allows you to manage that better.  

Note that PowerShell is case insensitive, so the parameters are as well

### INPUTS
None, there's nothing you can pipe to this  

### OUTPUTS
Either an array of string(s) for folder paths or a string reading userCancelError  

### EXAMPLE
Basic Choose Folder: `Get-ChooseFolder`  
That will give you a dialog that lets you choose a single folder

### EXAMPLE
Choose Folder with custom prompt:  
`Get-ChooseFolder -chooseFolderPrompt "My Custom Prompt"`  

### EXAMPLE
Choose folder starting in a specified folder:  
`Get-ChooseFolder -defaultLocation "Some unix path"`  

Note that with the default location parameter, you shouldn't have to escape spaces, single quotes etc. Since this is expecting double quotes around the string, if you use a double quote in the file path, you'd have to escape it. HOWEVER, this is WHERE IT GETS WEIRD, because you have to combine unix AND PowerShell escaping.  

For Example, say the path you want to pass is: /Users/username/Pictures/Bill"s amazing pictures - to get that to work, you'd have to enter: "/Users/username/Pictures/Bill\`"s amazing pictures" because that will allow PowerShell to escape the double quote and pass the string: "/Users/username/Pictures/Bill\"s amazing pictures" to the unix command.  

Try to avoid this, but if you can't, then the order is "PowerShell escape the string so Powershell passes a Unix-escaped string to the Unix command". If it makes your head hurt, JOIN THE CLUB  

ALSO IMPORTANT: avoid ~. It doesn't work. There's probably some escape magic that makes it work, but I'm too lazy to try to find it.  

### EXAMPLE
Choose folder showing invisible folders:  
`Get-ChooseFolder -showInvisibles $true`  

The default for show invisibles is false. Note that in PowerShell, `$true` is True, `$false` is False. Using those without the $ will create a null-valued expression. The $ is IMPORTANT for bools!

### EXAMPLE
Choose folder allowing multiple selections:  
`Get-ChooseFolder -multipleSelectionsAllowed $true`  

The default is false, it's a bool, so $true/$false  

### EXAMPLE
 Folder and allow seeing the inside of packages:  
`Get-ChooseFolder -showPackageContents $true`  

As with the other bools, the default is false, $true/$false to correctly set. This is mainly if you want to get paths inside of macOS packages, i.e. Application Packages. By default, selecting an application file would return a path to that app, so /Applications/Microsoft Word. Setting this to true lets you see inside the application bundle and select folder(s) inside that.  
