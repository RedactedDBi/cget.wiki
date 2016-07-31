# Package Format

```
{
	"name": "My Cool C/C++ Package",
	"license": "MIT",
	"type": "cmake",
	"description": "An example of a project descriptor, for sharing",
	"require": {
		"example/lua": "^5.0"
	},
	"require-dev": {
		"example/gpu-profiler": "~1.1"
	},
	"source": "src"
}
```

# Consumer Format

```
{
	"name": "My Cool C/C++ Project",
	"license": "MIT",
	"type": "project",
	"description": "An example of a project descriptor, for sharing",
	"require": {
		"example/lua": "^5.0"
	},
	"require-dev": {
		"example/gpu-profiler": "~1.1"
	},
	"source": "src"
}
```