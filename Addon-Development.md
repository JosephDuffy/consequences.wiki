# Addon Development

Consequences aims to make it easy for addons to be developed by developers with a range of experience.

This guide aims to help both novices and experienced developers get started with developing Consequences addons.

If you would like somewhere to start, please take a look at 

## TypeScript vs JavaScript

Consequences is developed in [TypeScript](https://www.typescriptlang.org/), which means that addons can take advantage of type safety. It is **highly encouraged** that you write your addon in TypeScript, especially while Consequences is in active development and unstable (version < 1.0).

If you are unfamiliar with TypeScript it is a superset of JavaScript, meaning all 

## Helping Consequences Find Your Addon

By default Consequences will look in your globally-installed npm packages directory, which is output via `npm root -g`. If this isn't convenient or you wish to only use a subset of addons, the `CONSEQUENCES_MODULES_PATH` environment variable can be used instead. Note that when the `CONSEQUENCES_MODULES_PATH` environment variable is set Consequences will _only_ look in this directory.

## Ensuring Your Addons Offers What Consequences Expects

The first thing to note is that when your addon is `require`d the `default` export MUST be an object that conforms to [`AddonInitialiser`](https://github.com/JosephDuffy/consequences/blob/master/src/models/AddonInitialiser.ts).