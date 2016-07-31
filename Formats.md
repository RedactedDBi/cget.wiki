# Package Format

Inspired by the [dub format](https://code.dlang.org/package-format?lang=json)

## Basic universal usage
```
{
	"name": "example/my-cool-project",
	"homepage": "http://mycoolproject.com",
	"authors": ["Some Dude"],
	"license": "MIT",
	"type": "package",
	"description": "An example of a project descriptor, for sharing",
	"source": "src",
	"dependencies": {
		"example/lua": "^5.0",
		"example/gpu-profiler": "~1.0"
	}
}
```

## Minimum for consumer usage, w/ dependency
```
{
	"dependencies": {
		"example/lua": "^5.0"
	}
}
```



