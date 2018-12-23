Welcome to the game-launcher wiki!
<pre>
{
	"title": "My Game Title",
	"splashscreen": "/path/to/splashscreen.png",
	"icon": "/path/to/icon.png",
	"launchers":
	[
		{
			"executable": "/path/to/game_optimized.bin",
			"arguments": "--fullscreen",
			"required_cpu_features": ["SSE2"],
			"required_libs": [],
		},
		{
			"executable": "/path/to/game_default.bin",
			"arguments": "--fullscreen",
			"required_cpu_features": [],
			"required_libs": [],
		}
	]
}
</pre>