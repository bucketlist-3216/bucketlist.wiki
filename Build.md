# Setting up a dev environment

Project Stack:
- React + Webpack + Babel for front-end (in `./src/client`)
- Node + Express for back-end ( in `./src/server`)

## Step 1: Obtain a copy of the repository
- Install Git
- Clone the repo at [here](https://github.com/bucketlist-3216/bucketlist.git).

## Step 2: Install dependencies
Install necessary tools and languages. 
```js
npm install
```

## Step 3: Run project locally 

Front end will be hosted on port `5000`. To run:
```js
npm run start:front
```
it will be accessible on `http://localhost:5000/`

Back end will be hosted on port `3001`. To run:
```js
npm run start:back
```
API queries will be called through `http://localhost:3001`

Note: This is currently a private project, in order to run the back-end you'll need to have the `config` files which ohlds the project's secrets. Contact any of the administrators for help. 

