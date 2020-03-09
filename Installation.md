### Installing

To get ChowMapper running on your system:

[Install Node.JS](https://nodejs.org/en/download/) (anything higher than version 10 should be fine)

[Install Yarn](https://classic.yarnpkg.com/en/docs/install/) or `sudo npm i -g yarn`

Clone this repo

```
git clone https://github.com/caf203/c1summit2020 && cd c1summit2020
```

Yarn install the dependencies

```
yarn install
```

Go to `src/Constants.js` and populate the required key constants with your own

Run the dev environment

```
yarn start
```

Go to http://localhost:3000

### Styleguide

ChowMapper follows the JavaScript standard [Standard](https://standardjs.com/)

```
yarn run lint
```

That's it!
![landing page](https://imgur.com/BdKWt70.png)

## Deployment

[How to deploy Create React App](https://create-react-app.dev/docs/deployment/)

## Built With

* React
* Yelp's Fusion API
* Google Places API
* Tensorflow.js
* A dollop of creativity