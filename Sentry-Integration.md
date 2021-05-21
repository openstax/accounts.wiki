Sentry is used to capture transactions and errors from Accounts.

The data can be viewed at sentry.io in the Accounts project.

Sentry is initialized in the [deployment](https://github.com/openstax/tutor-deployment/blob/077d21c0168a2f4b066e3e2b73183765bc419466/roles/sentry/templates/config/initializers/sentry.rb.j2), not in the repo. 

To test Sentry locally for development, the config will need to be copied to another initializer in the repo, but it should not be checked in.