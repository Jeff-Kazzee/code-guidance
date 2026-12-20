# Docker

**Default:** use Docker if the project ships a container or needs a repeatable multi-service environment. Don’t add it to static hosting or Cloudflare Workers out of habit.

- Match the runtime the application actually needs. Use the project’s lockfile and immutable install command. Alpine, Debian and distroless are tradeoffs, not defaults for every app.
- Build separately and copy only what the runtime needs into the final image. Keep development watchers and dependency caches out of production.
- Use .dockerignore, don’t bake secrets into image layers, and run with the least privilege the workload needs.
- Start the final image and check an actual request or process workflow. A successful image build is not a successful deploy.
- Public client-side runtime configuration is not secret configuration. Don’t expose private environment variables through a configuration endpoint.

Reference: [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/).
