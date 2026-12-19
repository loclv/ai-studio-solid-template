# Rsbuild project

## Setup

Install the dependencies:

```bash
bun i
```

## Get started

Start the dev server, and the app will be available at [http://localhost:3000](http://localhost:3000).

```bash
bun dev
```

Build the app for production:

```bash
bun run build
```

## Google AI Studio Build requires its sandboxed preview server to run on port 3000

Because of this infrastructure rule, any web app generated in Build mode is configured by default to bind to port 3000 (and host 0.0.0.0) so the internal reverse proxy can render the live preview.

[1] (https://discuss.ai.google.dev/t/bug-ai-studio-build/183265),
[2] (https://github.com/mjrestivo16/Claude-Prompts/blob/main/Google/ai-studio-build.md)

Why Port 3000 Is Enforced

- Sandbox Reverse Proxy: Inside Google AI Studio's cloud container, an nginx reverse proxy routes all preview traffic exclusively to port 3000. Other common default ports (like Vite's 5173 or 8080) are unreachable from outside the container.
- Generated Configs: Because of this constraint, AI Studio explicitly configures package.json ("dev": "vite --port=3000 --host=0.0.0.0") or vite.config.ts to lock onto port 3000. That setting carries over when you export the ZIP or sync to GitHub.

[1] (https://github.com/mjrestivo16/Claude-Prompts/blob/main/Google/ai-studio-build.md), [2] (https://discuss.ai.google.dev/t/bug-ai-studio-build/183265), [3] (https://advantailabs.com/blog/how-to-deploy-a-google-ai-studio-app)

## Progressive Web App

Read more at "./docs" folder.

## Resources

To learn more about Rsbuild, check out the following resources:

- [Rsbuild documentation](https://rsbuild.rs) - explore Rsbuild features and APIs.
- [Rsbuild GitHub repository](https://github.com/web-infra-dev/rsbuild) - your feedback and contributions are welcome!
