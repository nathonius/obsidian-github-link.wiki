If accessing a private repo or using the [currently assigned issues](https://github.com/nathonius/obsidian-github-link/wiki/Codeblocks#list-my-assigned-issues) query, an authentication token is required.

> ⚠️ **WARNING**: Tokens will be stored in plain text. Use at your own risk.

# Requirements

In most cases, authentication only requires a GitHub account. If attempting to use a token for a private repository owned by another organization, it may be required to install and set up the [GitHub CLI](https://github.com/cli/cli).

Once a token is acquired, create a new account with a name and token in GitHub Link plugin settings. A list of organizations or users to use the token for can also be provided.

![CreateNewAccount](https://github.com/nathonius/obsidian-github-link/assets/4851889/f61c3ee9-007c-4699-99fc-0580082e4317)

# Options

There are four different options for authentication, presented here in order of preference.

## Automated token generation

This is the preferred method of authentication - a unique token is generated for use only by Obsidian GitHub Link, and can be revoked at any time.

During account creation in plugin settings, click "Generate token". In the modal that opens, copy the code and click the [device login link](https://github.com/login/device).

![DeviceCode](https://github.com/nathonius/obsidian-github-link/assets/4851889/0401ba5a-2db6-4773-9815-3b51d871a5ba)

Paste the code on GitHub and follow the prompts to authorize the plugin. The modal in Obsidian will automatically close once the token is received.

![PasteDeviceCode](https://github.com/nathonius/obsidian-github-link/assets/4851889/ae4a48ec-6f4c-41ba-8f9b-115ea1285a3f)

## Access token (fine-grained)

## Access token (classic)

## CLI access token