## Pre-install
**nvm**
1. Install [nvm](https://github.com/nvm-sh/nvm#installing-and-updating)
2. Install node 12 or above: `nvm install 12`

**MongoDB**
1. Install MongoDB
   - Instructions for installing MongoDB for WSL can be found [here](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-database#install-mongodb)
2. Start your local MongoDB instance: `mongod --fork`
3. Alternatively, you could use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) if you don't want to setup a local instance

## Install
1. Clone this repo: `git clone git@github.com:kylehoover/archivist.git`
2. In the root folder
   - Install dependencies: `yarn`
   - Add a `.env` file (use `.env.example` as a template)
3. In the client folder
   - Install dependencies: `yarn`
   - Add a `.env` file (use `.env.example` as a template)

## To Do
- [ ] Create setup script for installing dependencies, creating .env files, creating superuser, populating database with default values, etc.


