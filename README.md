# Cache npm dependencies in GitHub Actions

The working project for the guide [Cache npm dependencies in GitHub Actions](https://nhslab.net/blog/cache-npm-github-actions/).

## Use it

1. Click **Use this template** to make your own copy.
2. Open the **Actions** tab of your copy and run the workflow, or push a change.
3. Open the `test` job. Look at **Set up Node** and **Post Set up Node** to see the cache messages.

You need Node.js 24 to run it on your computer:

```bash
npm ci
npm test
```
