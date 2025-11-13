# PocketBase on Northflank

This template lets you deploy PocketBase on Northflank in one click.  
It downloads and runs the version you specify in the environment variable `PB_VERSION` at runtime.  
No rebuilds or manual setup are required.

## How it works

When the container starts, it:
1. Reads the `PB_VERSION` environment variable.
2. Downloads that PocketBase release from GitHub.
3. Starts the web server on port 8080.

You can change `PB_VERSION` anytime in Northflank to deploy a different version.

## Environment variable

| Name | Description | Default |
|------|--------------|----------|
| PB_VERSION | PocketBase version to deploy (from GitHub releases) | 0.32.0 |

Example:

## Deploy

Click the button below to deploy to Northflank:

[![Deploy on Northflank](https://assets.northflank.com/deploy_to_northflank_smm_36700fb050.svg)](https://northflank.com/stacks/deploy-pocketbase)

## Links

- [PocketBase documentation](https://pocketbase.io/docs)
- [PocketBase releases](https://github.com/pocketbase/pocketbase/releases)
- [Northflank documentation](https://northflank.com/docs)
