* `useSession` - Initialise session from cookie
* `useSession` - Initialise session from jwt
* `fetchSession` - Fetch the account from the database based on the session identifier
* `checkSession` - Check that the users is logged in i.e the previous fetchSession returned a user
* `onboardedMiddleware` - Check if the user set their role and/or default model credentials
* `csrfMiddleware` - Makes `req.csrfToken()` available to put in pages/json responses for GETs, or checks the `_csrf` body validity for POST/PUT/DELETE/etc
* `setPermissions` - Set res.locals.permissions based on the current org/team context
* `hasPerms` - Check if a single, or multiple (or/any) permissions are true
* `checkSubscriptionPlan` - Check for a specific subscription plan
* `checkSubscriptionBoolean` - Check if the subscription plan has a boolean set to true e.g. `dataConnections` in `PricingMatrix`
* `checkSubscriptionLimit` - Check if a number usage e.g. `users` (number of team members) is below the limit in `PricingMatrix`
* `checkResourceSlug` - Check if the :resourceSlug param (team id) is valid for the current user and set `matchingTeam` and `matchingOrg` locals
* `checkResourceSlug` - Same thing but checks a query string
* `setDefaultOrgAndTeam` - Set `matchingTeam` and `matchingOrg` locals based on the `currentTeam` from the session account.