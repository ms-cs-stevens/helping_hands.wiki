# Welcome to the helping_hands wiki!

## Please follow the following steps for installation and deployment to heroku.

### Installation

#### Setting up the installation
1. `yarn install` or `npm install`

### Create a file with the exact name `variables.env` and copy the contents for `variables.env.sample` in the newly created file

#### Running the app on local
1. `yarn start` or `npm start`

#### Watching the logs
1. `yarn serve` or `npm run serve`

### Branching Strategy
1. Create a branch from `master`.
2. Do your work and create a pull request pointing to the `master` branch.
3. Whenever you get conflicts on your pull request, use `git rebase` to rebase and fix your conflicts with master & DO NOT USE `git merge`
4. Get it approved by at least 2 team members.

### Deployment: 

#### Our web application will always point to the `staging` branch, here we will do our testing and everything. Once it has been tested and approved, PR will be merged to the `master` branch.

1. Once your work is approved, merge your code to the `staging` branch by following these steps:
* git checkout staging
* git pull origin staging
* git merge "YOUR_BRANCH_NAME"
* git push

2. Once pushed, your changes will automatically get deployed to https://helping-hands-1.herokuapp.com/
