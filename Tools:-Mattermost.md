[Mattermost](https://mattermost.com/) is an open source platform for collaboration and project management.

[Mattermost Documentation](https://buildmedia.readthedocs.org/media/pdf/mattermost-docs/latest/mattermost-docs.pdf)


## Integrate your Github repository with Mattermost
There are a few steps needed to connect a Mattermost channel with a Github repo.
### Add the Mattermost webhook
1. Go to the "Settings" page for your Github repo.
2. On the left panel, click on "Webhook" and then hit "Add webhook".
3. In the box for "Payload url", copy https://greengroup.cloud.mattermost.com/plugins/github/webhook
4. Content type is appliacation/json
5. Secret: Get it from Jason.
6. Select "Just the push event".
7. Add/Save this webhook.

### Connect to your Mattermost channel
1. Connect your github account to the channel: `/github connect private`
2. Accept the connection to github when prompted. To verify, enter `/github me` and your account name will appear if your account is successfully connected.
3. Go back to the channel and enter : `/github subscriptions add owner/repo pushes ` . Here your github account name replaces "owner" and the repo name goes for "repo".

You are all set. Test if your channel gets a notification when some new edits are pushed in the repo.