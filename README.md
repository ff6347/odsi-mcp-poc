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

```json
{
	"$schema": "https://openapi.vercel.sh/vercel.json",
	"services": {
		"berlin-open-data-mcp": {
			"root": "berlin-open-data-mcp",
			"entrypoint": "Dockerfile"
		},
		"datawrapper-mcp": {
			"root": "datawrapper-mcp",
			"entrypoint": "Dockerfile"
		}
	},
	"rewrites": [
		{
			"source": "/berlin-open-data-mcp/(.*)",
			"destination": { "service": "berlin-open-data-mcp" }
		},
		{
			"source": "/datawrapper-mcp/(.*)",
			"destination": { "service": "datawrapper-mcp" }
		}
	]
}
```

Compared to the `vercel.json` file above, we specify the `entrypoint` to use the Dockerfile in each service.
