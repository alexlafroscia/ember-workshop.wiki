# Getting Started

To make the workshop easier and allow us to make the most of the limited time we have, it would be _really beneficial_ if you have the development environment set up in advance.  This doc will guide you through the process so that we can jump right into learning about the framework when we're all together.

A quick note about vocabulary: "Ember" sometimes refers to [`Ember.js`](https://github.com/emberjs/ember.js), the JavaScript framework, and other times refers to the [Ember CLI][ember-cli], the tool that you use to develop Ember applications, providing the development server, dependency management, deployment and testing tools, etc.  What we need to set up ahead of time is the Ember CLI; we'll be covering the details of the framework during the workshop.

## Installing the Ember CLI

The [Ember CLI][ember-cli] is written in JavaScript, and thus requires you to have Node.js, NPM and Bower installed.  There are two options for doing this; installing these programs locally or working in a cloud development environment.  We'll cover instructions on doing either of these things in the following tutorial.  If you're already familiar with Node and just need to know what to install, just check out the [dependency overview](#dependency-overview).  If you need to start from scratch, head over to the [Window](#windows-instructions), [OSX](#osx-instructions) or [Linux](#linux-instructions) depending on which operating system you use.  If you just can't get things going, feel free to get set up in a cloud-based environment; Nitrous.io is the only one that will work for this for free (trust me, I tried all of them) and they provide detailed instructions for working with Ember [here][nitrous-instructions].

> **Disclaimer:**   I **highly, highly, highly** recommending working locally -- it will save you a lot of frustration in the long run.  If you're running a Unix-based operating system, this shouldn't be a problem at all.  Windows users sometimes run into snags, but it still isn't too hard to get going.  _Please_ try getting it set up locally before falling back to the cloud environment.



### Dependency Overview

If you're familiar with Node.js and the JavaScript community, and just need to know what to install, here's the run down.  Note that Bower and the Ember CLI should be installed *globally* with the `-g` flag:

```txt
Node:      0.12.0
NPM:       2.13.4 (other versions are probably fine too)
Bower:     1.6.5
ember-cli: 1.13.8
```

If you have all that, you're good to go! Just jump down to [setting up this project](#setting-up-this-project) to finish things up!

### OSX Instructions

### Windows Instructions

### Linux Instructions

## Setting up this Project

Now that we have Node, NPM and the Ember CLI installed, we're almost done.  Clone this repository to your computer and then follow the following steps:

```bash
$ cd path/to/this/repo
$ npm install
$ bower install
```

NPM will take a while to do it's thing; that's OK.  Just let it un

[ember-cli]: https://github.com/ember-cli/ember-cli "Ember CLI Build Tool"
[nitrous-instructions]: https://community.nitrous.io/tutorials/getting-started-with-ember-cli