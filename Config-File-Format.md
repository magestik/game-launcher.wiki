<pre>
{
	"title": "My Game Title",
	"splashscreen": "/path/to/splashscreen.png",
	"icon": "/path/to/icon.png",
	"configurations":
	[
		{
			"executable": "/path/to/game_optimized.bin",
			"working_directory": "~/",
			"parameters": ["--fullscreen"],
			"required_cpu_features": ["SSE2"],
			"required_libs": [],
		},
		{
			"executable": "/path/to/game_default.bin",
			"working_directory": "~/",
			"parameters": ["--fullscreen"],
			"required_cpu_features": [],
			"required_libs": [],
		}
	]
}
</pre>

The **title** is not mandatory but it is highly recommended because the it will be empty otherwise.

If the **splashscreen** is missing, or the file does not exist, the splashscreen window will not be displayed but the game will still launch correctly. This is useful for games that want to use the detection mechanism provided but don't need a splashscreen (maybe because the game is loading really fast).

The **icon** is optional (default icon from the system will be used if missing).

A list of **configurations** must be provided, otherwise an error will be shown. They must be sorted by priority (highest priority first). The first matching configuration will be used, hence it is recommended to provide a default configuration with minimum requirements. It is possible to have a unique configuration, this is useful for games that just want the splashscreen window.