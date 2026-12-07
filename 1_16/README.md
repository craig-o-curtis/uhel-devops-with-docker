# Tiny web app for exercise 1.16

This Python HTTP server responds to requests with a greeting. It listens on the `PORT` environment variable, which lets a cloud host choose the port.

## Run locally with Docker

From this directory:

```sh
docker build -t tiny-cloud-app .
docker run --rm -p 10000:10000 tiny-cloud-app
```

Then open <http://localhost:10000>.

## Deploy on Render

Create a Web Service from this GitHub repository. Set the Root Directory to `1_16`, choose Docker as the runtime and the Free plan, then deploy. Render builds this directory's Dockerfile and provides a public URL.
