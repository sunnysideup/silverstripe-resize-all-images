# Silverstripe Resize All Images
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-resize-all-images.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-resize-all-images)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-resize-all-images/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-resize-all-images/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-resize-all-images/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-resize-all-images?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/resize-all-images/version)](https://packagist.org/packages/sunnysideup/resize-all-images)
[![License](https://poser.pugx.org/sunnysideup/resize-all-images/license)](https://packagist.org/packages/sunnysideup/resize-all-images)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/resize-all-images/d/monthly)](https://packagist.org/packages/sunnysideup/resize-all-images)


## TL;DR

### How to run it

Firstly, review [Resizing Module](https://github.com/sunnysideup/silverstripe-scaled-uploads/) and set up the right configuration.

Then run the command listed below.  Firstly do a dry run and review the results. This only runs from the command line:

```shell
vendor/bin/sake dev/tasks/resize-all-images
vendor/bin/sake dev/tasks/resize-all-images --for-real=1
```

If you find that your images are not showing in the browser, even though they exist in the database and even though they exist in the filesystem then you should check their hashes. This is how you can fix all the hashes on your site:

```shell
vendor/bin/sake dev/tasks/fix-hashes
vendor/bin/sake dev/tasks/fix-hashes --for-real=1
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/resize-all-images
```

### Configuration



In the `_config` folder you will find the `resize-all-images.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `resize-all-images.yml.example` files into your
`mysite/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
