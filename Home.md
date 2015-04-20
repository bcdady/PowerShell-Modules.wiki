Welcome to the PowerShell-Modules wiki!
[] Rename, since PSModule is already claimed in PSGet / OneGet

## Improvements
+ Consolidate numerous Functions in PrinterFunctions.ps1 (add [switch]parameters instead of unique  / redundant? functions
+ Improved PSLogger to accept variable for the calling function; including msgSource for Show-Progress
+ Streamlined to not require -Function for Show-Progress, and added default values for convenience if/when functions are called from ConsoleHost

### ProfilePal
+ Start-RemoteDesktop
  + Enhanced function with new parameters for -ScreenSize, including a 'shortcut' parameter for -FullScreen

+ Added Write-Log cmdlets before all major steps in Sperry.psm1

## Bug tracking list
+ Connect-WiFi returns $true even if the named SSID is not in range and/or wifi doesn't connect to it
+ Find and fix all instances of Write-Log … -Function that do not pass $PSCmdlet.CommandOrigin
+ New-AdminConsole needs to NOT lock up the prior host
	- Removed -wait parameter
+ New-AdminConsole is not loading a profile
	- Load profile by default, but added a [switch] parameter to support -noprofile


### ProfilePal
+ New-Profile
 + (209 char:54) "Cannot bind argument to parameter 'Path' because it is null".
Update profile_string_content to pass current $profile context by shortname, instead of $PSCommandPath

+ Start-CitrixReceiver hangs Set-workplace after "VERBOSE: Need to elevate privileges for proper completion ... requesting admin credentials".
	- Opening Sperry.psm1 in 'Admin' ISE hangs other progress
	
## Publish
[] Create new Github repository for each module originally contained within
[] Test modules and functions in Windows 10
[] Create / update readme.md per module / repository
[] Create 'home' page; post intro / anouncement to blog

[] Create new module / function(s) for writing Github readme.md from PowerShell:
 -- get-command -module $modulename | Select-Object Name,CommandType | Format-Table -Autosize
