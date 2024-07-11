# Understanding .env Files in Flutter Projects

A `.env` file, or environment file, is a simple text file used to store environment variables, which are configuration settings used by your application. In the context of our app, the `.env` file allows you to define key-value pairs for sensitive information such as API keys, database credentials, and other configuration settings.

This file is crucial as it keeps these settings separate from our codebase, enhancing security and manageability. By using a .env file, we can easily configure different settings for various environments (development, staging, production) without modifying the actual code. This practice not only safeguards sensitive information but also streamlines the process of deploying and maintaining the application across different stages, ensuring consistency and reducing the risk of errors. Therefore, having a .env file properly set up before starting to code is essential for maintaining a secure, organized, and efficient development workflow.

> TL;DR: We use `.env` to store secrets that do not belong in our public repository.


# Okay, but what is `dotenv.org`?

Think of it as a handy tool that helps you manage all those pesky configuration settings for your app—like API keys, database connections, and secret tokens. Instead of hardcoding these sensitive pieces of information directly into your code (which is a big no-no), you stash them in a .env file. This file is basically a simple text file that sits quietly in your project, holding all your environment variables.

# How we use `.env`

When starting your Linum journey with us, after having set up the repository on your local machine, you will still need to get the right `.env` configuration, **or your app will not run.**

At Linum, we employ `dotenv.org` to safely and securely exchange the latest .env configuration which is then used to store secrets needed in some of our dependencies and applications.

# Step-By-Step

There are two use cases when using dotenv: Either you are setting up your dotenv for the first time (or setting up a new machine, which counts as the first time), or you need to make changes to your local copy of the `.env` file (either you are retrieving the latest changes from remote, or you are editing and pushing a new version).

> Note: You will also need `npm`.

## Setup

### IMPORTANT

**NEVER PUSH `.env` OR `.env.me` OR ADD IT TO VERSION CONTROL!!!**
`.env` contains secret keys, it being untracked is the very reason why we use dotenv in the first place. So it should be an absolute no-brainer that it does not belong in our repo.
`.env.key` is your personal auth key used to decrypt the contents of `.env`, thus it is for your eyes only, too.

### First-Time Setup (Login)

Follow these steps if you are setting up dotenv for the first time:

- [ ] Log into dotenv with the authentication provided by our team. You can do this via the following command:

```bash
$ npx dotenv-vault@latest login
```

This assumes that a file called `env.vault` is in your directory. That file contains the non-confidential key for the vault where our configs are stored. If it doesn't exist yet, please contact @NightmindOfficial to clarify the issue.

Then you can continue your login (see guide [here](https://www.dotenv.org/docs/tutorials/sync.html)).

## Usage

[Push](https://www.dotenv.org/docs/dotenv-vault/push) and [Pull](https://www.dotenv.org/docs/dotenv-vault/pull) changes to our.env file:

```bash
$ npx dotenv-vault@latest push
$ npx dotenv-vault@latest pull
```

