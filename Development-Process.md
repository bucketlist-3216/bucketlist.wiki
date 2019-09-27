# Development Process


![image](https://user-images.githubusercontent.com/15785697/65804926-aa767000-e151-11e9-98fd-ad8b4dc92eaa.png)


## 1. Pull Request
- For any new feature development, bug fixes, enhancement etc, create a separate branch off the `dev` branch.
- Create a Pull Request **pointing** to `origin/dev` branch
- Once the PR is reviewed ad approved, merge PR to `origin/dev`. 
- Delete the branch after merging the PR (_We don't want to accumulate too many branches on the repo_).
- Afterward, merge other pending PRs, if any, to resolve all merge conflicts (and make sure it still works!)
- Once merge conflicts are resolve, merge `dev -> master`

_Note: PR review and approval have been enforced for everyone (including administrators)_

## 2. Using testing environment
[bucketlist-testing.herokuapp.com](https://bucketlist-testing.herokuapp.com/)

This environment is for our own testing during local development. If, for any reason, you require deployment to an online server to check your work. You should deploy it to the `testing` environment in Heroku. Just make sure no one else is using it before you start your deployment.
- Go to [Heroku Teams - Bucketlist](https://dashboard.heroku.com/teams/bucketlist/apps)  
- Click on `bucketlist-testing` app > Deploy > Manual Deploy > Choose branch to deploy
- Wait for your build to succeed
- Your branch will be 'live' on [bucketlist-testing.herokuapp.com](https://bucketlist-testing.herokuapp.com/)

## 3. Staging Environment
[bucketlist-mvp-staging.herokuapp.com](https://bucketlist-mvp-staging.herokuapp.com/)

A staging environment (stage) is an exact replica of a production environment for software testing. Here we do all our QA, find any bugs and make sure that things are working as expected before deploying to production.
Some key things to take note:
- Automatic deployment from `master` branch is set up for staging environment. That means each time we merge from `dev -> master`, Heroku will automatically deploy the `master` branch into our staging environment. 

## 4. Production Environment
[bucketlist-mvp.herokuapp.com](https://bucketlist-mvp.herokuapp.com/)

This is the basically the 'live' environment where actual users will be on and directly interact with. 
- Promotion from `staging -> production` is done on [Heroku Pipleline - Bucketlist](https://dashboard.heroku.com/pipelines/89d5054e-2252-4898-9f62-6ede742c6668)
- Once deployed, all changes will be 'live'.
<kbd>
<img width="1218" alt="1506430656-Screen-Shot-2017-09-18-at-12 04 55" src="https://user-images.githubusercontent.com/15785697/65803262-148c1680-e14c-11e9-943d-029592562e75.png">
</kbd>
