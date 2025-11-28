# Personal aerc Configuration
This is my personal configuration for the [aerc](https://github.com/rjarry/aerc) email client. It includes settings for accounts, keybindings, and UI preferences.

## Preview
![aerc preview](./assets/preview.png)

# Table of Contents
- [Overview](#personal-aerc-configuration)
- [Installation](#installation)
- [Configure Accounts](#configure-accounts)
  - [Gmail Account](#gmail-account)
  - [Outlook Account](#outlook-account)
    - [Oama configuration](#oama-configuration)

# Installation

- Make sure you have aerc installed. You can find installation instructions on the [aerc GitHub page](https://github.com/rjarry/aerc?tab=readme-ov-file#installation).
- Clone this repository to you local machine and copy the configuration files to your aerc config directory, usually located at `~/.config/aerc/`.

# Configure Accounts

All account configurations are located in the file [accounts.conf](./accounts.conf).

## Gmail Account

To set up a Gmail account, you need to create an app password for aerc to use. Follow these steps:

- Enable 2-Step Verification on your Google account by using the [2-Step Verification page](https://myaccount.google.com/signinoptions/two-step-verification).
- Create an app password specifically for aerc by using the [App Passwords page](https://myaccount.google.com/apppasswords).
> The password will look something like this: `abcd efgh ijkl mnop`
- Edit the [accounts.conf](./accounts.conf) file to make it look like this:

```
[Personal]
source        = imaps://username%40gmail.com:PASSWORD@imap.gmail.com:993
outgoing      = smtp://username%40gmail.com:PASSWORD@smtp.gmail.com:587
default       = INBOX
from          = Full Name <username@gmail.com>
cache-headers = true
folder-map = ~/.config/aerc/remap/gmail.conf
enable-folders-sort = true
folders-sort = INBOX, Archive, Sent, Starred, Important, Drafts, Spam, Trash
folders-exclude = [gmail]/[Gmail]/Trash
```

### IMPORTANT
- On the source and outgoing lines the mail address must be URL encoded. Replace `@` with `%40`.
- The password field must be replaced with the app password you created earlier and must URL encoded as well. Replace spaces with `%20`.

## Outlook Account

For outlook accounts you also need to make sure that [oama](https://github.com/pdobsan/oama) is installed.

### Oama configuration

- Initialize oama bt running `oama --help`, this will create the configurations files in `~/.config/oama/`.

- Edit the microsoft section in the  file `~/.config/oama/config.yaml` to look like this:

```yaml
microsoft:
    client_id: 9e5f94bc-e8a4-4e73-b8be-63364c29d753
    auth_endpoint: https://login.microsoftonline.com/common/oauth2/v2.0/devicecode
```
> The client_id is from thunderbird and you can find it [here](https://github.com/mozilla/releases-comm-central/blob/f415c0757ff7415f2d20b714ff3d0f57640b7a96/mailnews/base/src/OAuth2Providers.sys.mjs#L180).

- After this you can type `oama authorize microsoft username@outlook.com --device` and follow the instructions to authorize oama.

> If you get and errro regarding localhost make sure to have 127.0.0.1 mapped to localhost in your /etc/hosts file.
> 127.0.0.1 localhost.localdomain localhost

- Now you can edit the [accounts.conf](./accounts.conf) file to look like this:

```
[Personal]
source        = imaps+xoauth2://username%40outlook.com@outlook.office365.com?
outgoing      = smtp+xoauth2://username%40outlook.com@outlook.office365.com:587
default       = INBOX
from          = Full Name <username@outlook.com>
cache-headers = true
source-cred-cmd   = oama access username@outlook.com
outgoing-cred-cmd = oama access username@outlook.com
folder-map = ~/.config/aerc/remap/outlook.conf
enable-folders-sort = true
folders-sort = INBOX, Archive, Sent, Starred, Important, Drafts, Spam, Trash
folders-exclude = Calendar/Birthdays, Contacts, Notes, RSS Feeds, Sync Issues, Tasks, Deleted Items
```
### IMPORTANT
- On the source and outgoing lines the mail address must be URL encoded. Replace `@` with `%40`.
