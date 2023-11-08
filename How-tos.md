A collection of guides for specific types of contributions.

# Full release
A full release is a release that syncs `develop` with `master`. Full releases typically happen on a weekly release cycle which happens every  Monday.

To perform a full release, follow this process:
1. Make sure you have the latest changes on `develop`: `git checkout develop && git pull`
1. Determine what the next version should be. It should usually be a minor version bump. So if the version is currently 1.2.4 the next version should be 1.3.0 etc.
1. Branch off `develop`: `git checkout -b release/X.X.X`
1. Merge master into this branch (in case anything was merged into master that wasn't merged into develop): `git fetch && git merge origin/master`
1. Ensure all issues in this weeks testing document are addressed. 
    - Make any changes or fixes required locally.
    - Stage & commit your changes: `git commit -am "Describe your change"`
1. Increase the app's minor version in [package.json](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/package.json#L3) to the same version as the branch with `npm version minor`
1. Push your branch to github `git push origin HEAD` and [create a PR](https://github.com/centfinance/Symmetric.Frontend-v3/compare) with `master` as a title of `Release X.Y.Z` and a body of `Weekly Release`
1. Wait for checks to pass and ask for approval.
1. Once approved, change the merge type to "Create a Merge commit" and then merge your PR with `master`. It needs to be a merge commit to keep master and develop in sync. 
1. Create a new PR with your release branch but now set the base (the branch you want to merge into) to `develop`. Set `Release X.Y.Z (DM)` as title. Set the body of this PR to `Original: #XYZ` pointing to your last PR. 
1. After approvals, change the merge type to "Create a Merge commit" and merge your release into `develop`.
1. Draft a [new release](https://github.com/centfinance/Symmetric.Frontend-v3/releases/new) setting the release version and title of the release to the version number you set in step 4 (make sure to set the release target as `master`).
1. Add a description for your release that is similar in structure to previous full releases.
1. Publish your release.

# Hotfix release
A hotfix release is a release straight to the `master` branch and therefore an immediate deployment to the production apps. Hotfixes are for when something needs to go live before the next weekly release cycle which happens every week on a Monday.

To perform a hotfix, follow this process:
1. Make sure you have the latest changes on `master`: `git checkout master && git pull`
1. Branch off `master`: `git checkout -b hotfix/title-of-fix`
1. Make your changes locally.
1. Stage & commit your changes: `git add -A && git commit -m "Describe your change"`
1. Push your branch to Github and create a PR.
1. Once approved, merge your PR with `master`.
1. Create a new PR with your hotfix branch but now set the base (the branch you want to merge into) to `develop`.
1. After approvals, merge your hotfix into `develop`.
1. Draft a [new release](https://github.com/centfinance/Symmetric.Frontend-v3/releases/new) setting the release version and title of the release to the latest version number.
1. Add a description for your hotfix that is similar in structure to previous hotfix releases.
1. Publish your release.

# Add a new pool
Once a pool has been created there are two steps required to allow liquidity provision through the Symmetric UI. In most cases pool creation triggers an automatic review/whitelist process. If this is a new pool, you could try waiting 4-8 hours before going through the process of creating whitelist PR yourself. The steps below may be followed to create a manual request to integrate tokens into the UI. We are also very open to helping with token/pool integrations on our [Discord](https://discord.gg/z8hJqrFYs3).

1. Add the pool ID to the frontend allowlist.
1. Add the pool tokens to the symmetric Tokenlist that are not already included.

## Add pool ID to allowlist
1. If you're not a core repo contributor, [create a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork). Make sure to branch off the `master` branch.
1. Add your pool ID to the relevant network allowlist, e.g. `src/lib/config/mainnet/pools.ts` In `pools.ts` there are separate allowlists for Stable and Weighted pools, for example, if your pool is a Weighted pool add your ID to the `Weighted.Allowlist` array.
1. Commit those changes.
1. Push your branch to github and create a PR.
1. Request a review from a couple of core team members.

## Add tokens to Tokenlist
1. If you're not a core repo contributor, [create a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) on our [Tokenlists](https://github.com/centfinace/tokenlists) repo.
1. Add the token address to the relevant network array in `src/tokenlists/symmetric/tokens.ts`
1. Push your branch to github and create a PR.
1. Request a review from a couple of core team members.

# Add a new voting gauge
1. If you're not a core repo contributor, [create a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork). If you are a core contributor follow the [hotfix release process](https://github.com/centfinance/Symmetric.Frontend-v3/wiki/How-tos#hotfix-release).
1. Add the pool ID and network to the appropriate array in `voting-gauge-pools.ts` ([Mainnet](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/src/constants/voting-gauge-pools.ts#L8-L165), [Arbitrum](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/src/constants/voting-gauge-pools.ts#L182-L239) & [Polygon](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/src/constants/voting-gauge-pools.ts#L241-L318))
1. Set an environment variable with an Infura key: `export VUE_APP_INFURA_PROJECT_ID=<YOUR_KEY>`
1. Run the voting gauge generation script: `npm run generate:voting-gauges`
1. Add the pool ID to the relevant stakable allowlist array: [Mainnet](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/src/constants/pools.ts#L151-L193), [Polygon](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/src/constants/pools.ts#L237-L259) or [Arbitrum](https://github.com/centfinance/Symmetric.Frontend-v3/blob/develop/src/constants/pools.ts#L296-L313)
1. Stage & commit these changes: `git commit -m "Update voting gauge list"` (please avoid staging your change to `.env.development`)
1. Push your branch to github and create a PR.
1. Request a review from a couple of core team member.

If the PR looks good, a core team member will merge with the master branch and run through the hotfix release process.
