# Welcome to the helping_hands wiki!

## Please follow the following steps for installation and creating dummy data

## Installation

### Create a file with the exact name `variables.env` and copy the contents from `variables.sample.env` in the newly created file or just rename the `variables.sample.env` file to `variable.env`

Make sure you have MongoDB installed on your system and it's running.

#### Setting up the installation
1. `yarn install` or `npm install`

### Creating dummy data on the app
1. `yarn seed` or `npm run seed`
Checkout dump.js file for login credentials

#### Running the app on local
1. `yarn start` or `npm start`

### Branching Strategy
1. Create a branch from `master`.
2. Do your work and create a pull request pointing to the `master` branch.
3. Whenever you get conflicts on your pull request, use `git rebase` to rebase and fix your conflicts with master & DO NOT USE `git merge`
4. Get it approved by at least 2 team members.