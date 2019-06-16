# Basic

<pre>
{
	"configurations":
	[
		{
			"executable": "/path/to/game.bin"
			"working_directory": "~/",
			"parameters": [ "--fullscreen", "--auto" ],
		}
	]
}
</pre>

The game will be executed with the specified **parameters** (optional) in the correct **working directory** (optional).

# Splashscreen

<pre>
{
	"splashscreen":
	{
		"title": "My Game Title",
		"background": "/path/to/splashscreen.png",
		"animation": "/path/to/lottie.json",
		"icon": "/path/to/icon.png",
	},
	"configurations":
	[
		{
			"executable": "/path/to/game.bin"
			"working_directory": "~/",
			"parameters": [ "--fullscreen", "--auto" ],
		}
	]
}
</pre>

If the **splashscreen** element is missing, no window will be displayed but the game will still launch correctly. This is useful for games that want to use the detection mechanism provided but don't need a splashscreen (maybe because the game is loading really fast).

The **title** is not mandatory but it is highly recommended because it will be empty otherwise.

The **background** is not mandatory but is obviously recommended. This image is also used to compute the the splashscreen windows size. In case it is not specified (or if the file is missing) the window will be completely black and the window will have a default size (640x480).

The **animation** is optional and should point to a [lottie file](https://lottiefiles.com/).

The **icon** is optional (default icon from the system will be used if missing).

# Detection

## Library detection

<pre>
{
	"splashscreen":
	{
		"title": "My Game Title",
		"background": "/path/to/splashscreen.png",
		"animation": "/path/to/lottie.json",
		"icon": "/path/to/icon.png",
	},
	"configurations":
	[
		{
			"executable": "/path/to/game_VK.bin",
			"required_libs": [ "libVulkan.so" ],
		},
		{
			"executable": "/path/to/game_EGL.bin",
			"required_libs": [ "libGL.so", "libEGL.so" ],
		},
		{
			"executable": "/path/to/game_GLX.bin",
			"required_libs": [ "libGL.so", "libGLX.so" ],
		},
	]
}
</pre>

## CPU features

<pre>
{
	"splashscreen":
	{
		"title": "My Game Title",
		"background": "/path/to/splashscreen.png",
		"animation": "/path/to/lottie.json",
		"icon": "/path/to/icon.png",
	},
	"configurations":
	[
		{
			"executable": "/path/to/game_optimized.bin",
			"required_cpu_features": [ "AVX2" ]
		},
		{
			"executable": "/path/to/game_default.bin",
			"required_cpu_features": []
		}
	]
}
</pre>

When there is more than one configuration, the first one that matches the requirements will be used. Hence it is recommended to provide a default configuration with minimum requirements.
