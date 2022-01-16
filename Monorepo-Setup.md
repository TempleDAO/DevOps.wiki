This page describes how the monorepo is setup.

# General
* Merged dapp, protocol, analytics-backend projects into monorepo. git history preserved for `main` branch. Other branches won't be migrated.
* Change project names in package.json to `@temple/[name]` (instead of `@templedao/...`)
* Typescript, eslint, prettier configs elevated to root level. Can be overwritten at project level if needed
* Created a sample "Demo" shared lib to serve as a template on how to create future projects
* Reconfigured Vercel integration
  * Each project has its own Vercel Project
  * Disabled Vercel's OOTB github integration
  * Configured Github Actions to deploy projects to Vercel. 
  * We no longer need to add users to Vercel to get it to deploy. All PRs, stage main 'pushes' will be deployed. 
* GitHub Actions
  * Deploy to vercel for *every PR*, this will generate a preview PR url like `https://pr-134.preview.templedao.link`
  * Pushes (merging pr's) to stage will deploy to a stage url
  * Merging to main will deploy to prod
  * All this configured for dapp and analytics-api so far
* Branch protection. 
  * `main`. Require PR, 1 Reviewer, Reviewer must be in `core-dev` team
  * `stage`. Require PR, at least 2 reviewers
  * note (ALECKS): I temporarily gave myself permission to force-push to both branches. Will remove after migration is completed
* Add CODEOWNERS file. Simple as of now, the GitHub group `core-devs` have full ownership. 


# Workflow
1. branch off of stage
2. create PR
    - GH will deploy your PR to a "PR Preview URL", like:
      https://pr-xxx.preview.templedao.link
3. get at least 2 approvals on the PR review
4. Merged into stage
    - GH action will deploy stage to: https://stage.templedao.link
5. Open PR to merge into main
    - GH action will deploy PR to a "PR Previw URL"
6. PR to main can only be merged by someone in the TempleDAO/core-devs group
7. Merged into main
    - GH action will deploy main to production: https://templedao.link