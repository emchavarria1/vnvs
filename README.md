# vnvs
Brand new remake of website

## Authentication

This project uses GitHub Personal Access Tokens for authentication when interacting with GitHub APIs (e.g., fetching repository data, triggering workflows).

### Setting Up a GitHub Personal Access Token

1. Go to [https://github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **Generate new token** (classic or fine-grained, depending on your needs)
3. Give the token a descriptive name and select the required scopes:
   - `repo` – for accessing repository data
   - `workflow` – if triggering GitHub Actions workflows
4. Click **Generate token** and copy the value immediately (it will not be shown again)
5. Store the token securely (e.g., in a `.env` file — never commit it to source control)

### Using the Token

Add the token to your environment:

```bash
export GITHUB_TOKEN=your_personal_access_token
```

Or add it to a `.env` file in the project root:

```
GITHUB_TOKEN=your_personal_access_token
```

> **Note:** Never commit secrets or tokens to source control. Make sure `.env` is listed in `.gitignore`.
