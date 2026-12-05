# Remove Orphaned Elementals in the Silverstripe CMS

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-remove-orphaned-elementals.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-remove-orphaned-elementals)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-remove-orphaned-elementals/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-remove-orphaned-elementals/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-remove-orphaned-elementals/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-remove-orphaned-elementals?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/remove-orphaned-elementals/version)](https://packagist.org/packages/sunnysideup/remove-orphaned-elementals)
[![License](https://poser.pugx.org/sunnysideup/remove-orphaned-elementals/license)](https://packagist.org/packages/sunnysideup/remove-orphaned-elementals)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/remove-orphaned-elementals/d/monthly)](https://packagist.org/packages/sunnysideup/remove-orphaned-elementals)

## TL;DR

**Use at your own risk !**

Get rid of a ton of orphaned records.

Simply run:

```shell
vendor/bin/sake tasks:remove-orphaned-elements
```

and when you are happy, run it again with a confirm variable:

```shell
vendor/bin/sake tasks:remove-orphaned-elements --confirm
```

And you feel like a heavy weight has been lifted from your shoulders
(or you quickly restore your last sspak from backup).

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/remove-orphaned-elementals
```

### Configuration

In the `_config` folder you will find the `remove-orphaned-elementals.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `remove-orphaned-elementals.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
