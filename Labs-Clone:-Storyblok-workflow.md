Whether you're creating, editing or deleting content, the workflow is the same.

## Development

1. Make your changes in Storyblok space `labs-clone`.
2. Save them. Saving your changes allows you to preview them outside of the Storyblok iframe preview editor, though it is not strictly necessary to do so.
3. Get your changes approved/reviewed if necessary.

## Staging

1. Subscribe to Slack channel `#vercel-notifications` if you are not already subscribed.
2. Once your content changes are approved, click Publish button in Storyblok.
3. Look for deployment notifications in Slack.
4. Once your changes have been deployed (against git `develop` branch), visit the Vercel preview URL, which should have been published to the Slack channel, to review and double-check your changes.

## Production

1. When you want your changes to go to the live production site, coordinate with the dev team to open a merge PR to the git main branch.
2. Check your changes on the merge PR preview URL.
3. Once that PR is merged to main, wait for the production build to finish deploying (check Slack channel for notifications), then check your changes against the live site (e.g., https://labs-clone.vercel.app/). You may need to clear your browser's cache before you can see your changes.