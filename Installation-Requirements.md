# Autorunning on Startup
* Ensure auto-login to console is enabled
* Place skullOS folder in users home directory(e.g. /home//skullOS-32bit using the current release build profile)
* Chmod +x skullOS file
* Add the following to the end of the .bashrc file:
`#Uncomment these lines to prevent auto-start`
`cd skullOS-32bit`
`./skullOS run true`

# Stopping the autorunning
_Standard linux kill process_

# Required Libraries
* rpicam-apps full(Some RaspberryPi OS lite distros don't appear to come with it)