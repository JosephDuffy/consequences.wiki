# Addon Development

Consequences aims to make it easy for addons to be developed by developers with a range of experience.

This guide aims to help both novices and experienced developers get started with developing Consequences addons.

If you would like somewhere to start, please take a look at the [consequences-addon-boilerplate project](https://github.com/JosephDuffy/consequences-addon-boilerplate).

## Basics

Addons can offer a mix of variables and conditions. However, before these can be exposed the addon must be initialised.

### `AddonInitialiser`

Addon initalisation is done via your [`AddonInitialiser`](https://github.com/JosephDuffy/consequences/blob/master/src/models/AddonInitialiser.ts), which MUTS be exposed via the the default export when your addon's `main` script (as defined in the `package.json`) is `require`d.

The `metadata` property tells Consequences about your addon and its capabilities, such as the name and description of the addon, along with any required configuration your addons needs (such as set of credentials) and if your addon supports having multiple instances created.

The `createInstance` method MUST return a `Promise` that will either resolve to an instance of an `Addon`, or reject with an error.

### `Addon`

The [`Addon` interface](https://github.com/JosephDuffy/consequences/blob/master/src/models/Addon.ts) describes the functions and properties that your addon instance MUST implement. These are fairly self-explanatory, and include the metadata for this instance of the addon, and functions to retrieve the variables and conditions that the addon provides.

## Helping Consequences Find Your Addon

By default Consequences will look in your globally-installed npm packages directory, which is output via `npm root -g`. If this isn't convenient or you wish to only use a subset of addons, the `CONSEQUENCES_MODULES_PATH` environment variable can be used instead. Note that when the `CONSEQUENCES_MODULES_PATH` environment variable is set Consequences will _only_ look in this directory.

## TypeScript vs JavaScript

Consequences is developed in [TypeScript](https://www.typescriptlang.org/), which means that addons can take advantage of type safety. It is **highly encouraged** that you write your addon in TypeScript, especially while Consequences is in active development and unstable (version < 1.0).

If you are unfamiliar with TypeScript it is a superset of JavaScript, meaning it has all the features and syntax of JavaScript, simply adding type safety and a few other features.