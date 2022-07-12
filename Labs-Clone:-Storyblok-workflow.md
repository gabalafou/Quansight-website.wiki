Whether you're creating, editing or deleting content, the workflow is the same.

## Development

1. Make your changes in Storyblok space `labs-clone`. You will be able to see your changes as you make them in the Storyblok editor iframe preview. (You no longer have multiple different preview URLs to choose from; there is only one and it points to the latest code on the git `develop` branch.)
2. Save your changes. Saving your changes allows you to preview them outside of the Storyblok editor iframe preview (though previewing them outside of the Storyblok editor is not necessary).
3. Get your changes approved/reviewed if necessary.

## Staging

1. Subscribe to Slack channel `#vercel-notifications` if you are not already subscribed.
2. Once your content changes are approved, click Publish button in Storyblok. This will kick off a Vercel deploy with your content changes against the git `develop` branch.
3. Look for deployment notifications in Slack.
4. Visit the Vercel preview URL that was sent to the Slack channel to review and double-check your changes.

## Production

1. When you want your changes to go to the live production site, coordinate with the dev team to open a merge PR to the git main branch.
2. When the Vercel GitHub app comments on the merge PR with a preview URL, visit that preview URL to check your changes.
3. If it all looks good, coordinate with the dev team to merge the PR to `main`.
3. Once that PR is merged to main, wait for the production build to finish deploying (check Slack channel for notifications), then check your changes against the live site (e.g., https://labs-clone.vercel.app/). You may need to clear your browser's cache before you can see your changes.