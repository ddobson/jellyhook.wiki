# Getting Started on Unraid

_Note:_ This guide covers Unraid because that's where I deploy Jellyhook, but the steps should be similar no matter what platform you choose to run on.

## Step 1: Add GHCR to Docker

This project hosts its packages on GitHub, so you will need to ensure that your docker configuration on your Unraid server can find packages hosted with the [GitHub Container Registry](https://github.blog/news-insights/product-news/introducing-github-container-registry/).

### 1a: Create a GitHub personal access token

In GitHub, go to **Settings > Developer Settings > Personal access tokens > tokens (classic)** and create a new access token.

Name the token and configure your expiration date preferences. Give the token `packages:write` and `packages:read` scopes.

<img width="806" alt="image" src="https://github.com/user-attachments/assets/e2f32f72-6ea1-4933-8120-05ace41973bb" />

Save the token.

Copy the token value somewhere safe.

### 1b: Log into GitHub Container Registy

From a new shell on your Unraid server, log into into ghcr.io. using the token created in step 1a.

```sh
$ docker login ghcr.io -u <YOUR_USERNAME> -p <YOUR_GITHUB_TOKEN>
```