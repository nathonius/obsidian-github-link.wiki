If accessing a private repo or using the [currently assigned issues](https://github.com/nathonius/obsidian-github-link/wiki/Codeblocks#list-my-assigned-issues) query, an authentication token is required.

> ⚠️ **WARNING**: Tokens will be stored in plain text. Use at your own risk.

# Requirements

In most cases, authentication only requires a GitHub account. If attempting to use a token for a private repository owned by another organization, it may be required to install and set up the [GitHub CLI](https://github.com/cli/cli).

Once a token is acquired, create a new account with a name and token in GitHub Link plugin settings. A list of organizations or users to use the token for can also be provided.

![CreateNewAccount](https://github.com/nathonius/obsidian-github-link/assets/4851889/f61c3ee9-007c-4699-99fc-0580082e4317)

# Options

There are four different options for authentication, presented here in order of preference.

## Automated token generation

This is the preferred method of authentication - a unique token is generated for use only by Obsidian GitHub Link, and can be revoked at any time. It has the same scope as described in the classic access token section below.

During account creation in plugin settings, click "Generate token". In the modal that opens, copy the code and click the [device login link](https://github.com/login/device).

![DeviceCode](https://github.com/nathonius/obsidian-github-link/assets/4851889/0401ba5a-2db6-4773-9815-3b51d871a5ba)

Paste the code on GitHub and follow the prompts to authorize the plugin. The modal in Obsidian will automatically close once the token is received.

![PasteDeviceCode](https://github.com/nathonius/obsidian-github-link/assets/4851889/ae4a48ec-6f4c-41ba-8f9b-115ea1285a3f)

### Custom OAuth app

You can optionally provide your own OAuth app for more control and a larger request rate limit that is not shared with others. To do so, navigate to [OAuth Apps settings](https://github.com/settings/developers), and create a new application.

> If you wish to set up a complete oauth flow, you can do so, but that process will not be documented here. Instead, this documentation assumes you will use the device flow.

Fill in the form with the following values:

- Account name; use any name you'd like
- Homepage URL; use any URL you'd like, it does not need to be a real, accessible URL, just a valid URL format
- Authorization callback URL; use the same URL as the Homepage URL, but append `/auth`
- Enable Device Flow; you **must** check this box

Click `Register application` to create the app.

Because we are using the device flow, it is not actually necessary to have the client secret. We only need the client ID, which will be pasted in the field in Obsidian. Once that ID is set, clicking the "Generate token" button in plugin settings will use your newly created OAuth app.

## Access token (fine-grained)

Fine-grained access tokens can be generated in account Settings > Developer settings > Personal access tokens > Fine-grained tokens, or at [this link](https://github.com/settings/tokens?type=beta). Though currently in beta, fine-grained tokens restrict access to ensure the token used by the plugin can only read from GitHub, not make any changes.

For best results with the full suite of features offered by the plugin but no more, select "All repositories" or "Only select repositories" and grant the following permissions:

- Repository permissions
  - Contents (read-only)
  - Issues (read-only)
  - Pull requests (read-only)

Note that granting only a subset of these permissions will *probably* work if you're only using those features, but this is unsupported and may lead to plugin errors.

## Access token (classic)

Classic access tokens are similar to fine-grained, but are less restricted. The token should be created with the `repo` scope.

## CLI access token

> ⚠️ This token can do anything you can do. This plugin does not use any write APIs, but in the wrong hands the token could be destructive. Use at your own risk.

If other methods of authentication fail or attempting to use the plugin with a private repository that does not allow OAuth tokens, the CLI's access token can be used. After [setting up the GitHub CLI](https://github.com/cli/cli?tab=readme-ov-file#installation) and [authenticating it](https://cli.github.com/manual/gh_auth_login), use the `gh auth token` command, described [here](https://cli.github.com/manual/gh_auth_token).