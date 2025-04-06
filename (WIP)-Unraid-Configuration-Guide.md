# Getting Started on Unraid

_Note:_ This guide covers Unraid because that's where I deploy Jellyhook, but the steps should be similar no matter what platform you choose to run on. This guide covers getting webhooks set up to run for the `item_added` webhook.

## Step 1: Docker Login w/ GHCR

This project hosts its packages on GitHub, so you will need to ensure that docker can find packages hosted with the [GitHub Container Registry](https://github.blog/news-insights/product-news/introducing-github-container-registry/) on your Unraid server.

### 1a: Create a GitHub personal access token

In GitHub, go to **Settings > Developer Settings > Personal access tokens > tokens (classic)** and create a new access token.

Name the token and configure your expiration date preferences. Give the token `packages:write` and `packages:read` scopes.

<img width="806" alt="image" src="https://github.com/user-attachments/assets/e2f32f72-6ea1-4933-8120-05ace41973bb" />

Save the token.

Copy the token value somewhere safe.

### 1b: Log into GitHub Container Registy

From a new shell on your Unraid server, log into into `ghcr.io` using the token created in step 1a.

```sh
$ docker login ghcr.io -u <YOUR_GITHUB_USERNAME> -p <YOUR_GITHUB_TOKEN>
```

## Step 2: Configure the Jellyfin Webhook

This section assuemes you already have a Jellyfin server running and configured.

### 2a. Install the plugin

From your Jellyfin administration dashboard, go to **Catalog > Webhook > Install **.

### 2b. Configure the Item Added Webhook

Once installed, go to **My Plugins > Webhook > Add Generic Destination**.

Set the "Server URL" to the host name of your Jellyfin server instance. Jellyhooks will use this value to make API calls. The default host name for the official Jellyfin container installed from Unraid is simply "jellyfin".

Create a name for the webhook. Then fill in the webhook URL of the Jellyhook API container. By default, the API accepts traffic on port 8000, although if this port is occupied on your network, choose whatever free port you like and bind host traffic to this port when installing Jellyhook API in the next section. The destination path should be `http://{jellyhook-api-host}:{jellyhook-api-port}/hooks/item_added`.


Scroll down and select "Movie" under "Item Type". Select "Send All Properties". Add a header of `Content-Type: application/json`.

Save the webhook.

Make sure the webhook "Enable" box is checked.

<img width="740" alt="image" src="https://github.com/user-attachments/assets/e967435e-e5cc-43ec-9e51-28920d91b0ac" />

<img width="740" alt="image" src="https://github.com/user-attachments/assets/ae1c7067-5f02-42d2-81b7-9ad37ee3a71a" />

## Step 3: Deploy Containers

### 3a: Install RabbitMQ

Go to the Apps section of Unraid and install RabbitMQ. During setup, if you chose a different name or query port from the default, note these values as they will be needed later. Set the value of network to whatever network your Jellyfin server runs on. It is recomended to run docker services on their own docker network.

Once installed, you can optionally choose to create a new user and password.

### 3b. Install the Jellyhook API

From the Docker dashboard in Unraid, choose "Add Container." On the next page, configure the options for your deployment.

The container name should be whatever you chose in step two when setting up your webhook url.

The repository name should be `ghcr.io/ddobson/jellyhook-api:{tag_version}`.

If you chose not to use port 8000 when configuring your webhook, add a Port mapping of your chosen port to port 8000.

Ensure the required environment variables are set.

* **FLASK_ENV**: Set to `production` (recommended)
* **FLASK_APP**: Set to `api/main.py`
* **SECRET_KEY**: This can be whatever you like

Optionally set non-default RabbitMQ environment variables if you made changes in step 3a.

* **RABBITMQ_HOST**: defaults to `rabbitmq`
* **RABBITMQ_USER**: defaults to `guest`
* **RABBITMQ_PASS**: defaults to `guest`
* **RABBITMQ_VHOST**: defaults to `/`

<img width="1112" alt="image" src="https://github.com/user-attachments/assets/df609cd3-ab1f-4f09-9b34-cc43dd41b019" />


