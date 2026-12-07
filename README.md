# Odis MCPs on Vercel.com

To deploy the odis berlin-open-data-mcp or datawrapper-mcp on Vercel.com, you can fork the [original repository](https://github.com/technologiestiftung/open-data-mcps) and deploy them from there. To do so you need to add a `vercel.json` file to the root of your repository.

```json
{
	"$schema": "https://openapi.vercel.sh/vercel.json",
	"services": {
		"berlin-open-data-mcp": {
			"root": "apps/berlin-open-data-mcp",
			"runtime": "container"
		},
		"datawrapper-mcp": {
			"root": "apps/datawrapper-mcp",
			"runtime": "container"
		}
	},
	"rewrites": []
}
```

What if you don't want to maintain your own fork?

This repository shows how to pull the already built images from GitHub Container Registry (ghcr) into a nearly emtpy Dockerfile and how to configure vercel to use them.

## Dockerfile

```Dockerfile
# Usage of latest is discouraged in production
FROM ghcr.io/technologiestiftung/open-data-mcps:latest
EXPOSE 8080
```

We only need to specify the image. The `EXPOSE` line is optional.

You can find the release tags for both [images here on GitHub](https://github.com/orgs/technologiestiftung/packages?repo_name=open-data-mcps).

## Vercel.json

Take a look at the [vercel.json](vercel.json) file in this repository.

There are three things different from the default vercel.json file:

- `entrypoint` - Instead of using runtime container we use a entrypoint Dockerfile directive to pull the image from ghcr.io.
- `rewrites` - We use rewrites to map the root path to the MCPs.
- `transforms` - We use transforms to remove the full path vercel passes to the containers. Without it the Express server in the container does not know how to handle the request to `<protocol>://<domain>/berlin-open-data-mcp/{mcp|health}`
