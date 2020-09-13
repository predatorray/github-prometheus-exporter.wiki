## Why do we need authentication?

### Public Github

Although currently, we do not rely on any API that requires authentication, there is a rate limit when requesting the public Github API server.

As stated in the [Github API doc](https://developer.github.com/v3/#rate-limiting),

> For unauthenticated requests, the rate limit allows for up to 60 requests per hour.

> For API requests using Basic Authentication or OAuth, you can make up to 5000 requests per hour.

In other words, if you do not provide any authentication, the `scrape_interval` could only be `2m` at least since there will be two API calls per scrape. In contrast, you can set any reasonable `scrape_interval` if it is provided.

### Private Github/Repository

If your repository is private or hosted on a corp private Github server, the authentication will be mandatory.

## How to generate an Access Token?

Go to **Settings** / **Developer settings** / **Personal access tokens** (for the public Github users, click [this link](https://github.com/settings/tokens/new)).

In the **scopes**, select **repo** if it is a personal repo, or **read:org** if it belongs to an org.

After that, set these two environment variables `GITHUB_USER` and `GITHUB_ACCESS_TOKEN` in your container.