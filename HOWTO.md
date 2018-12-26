
Launch the game through the provided executable, passing your [settings file](Settings-File-Format) as an argument :

`GameLauncher /path/to/MyGameSettings.json`

The first matching executable will be launched. In your game, you can hide the splashscreen window when you're ready to show your own window by sending "SIGUSR1" to the launcher. You can do this like that :

`kill(getppid(), SIGUSR1);`