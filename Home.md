# Getting Started

To make the workshop easier and allow us to make the most of the limited time we have, it would be _really beneficial_ if you have the development environment set up in advance.  This doc will guide you through the process so that we can jump right into learning about the framework when we're all together.

A quick note about vocabulary: "Ember" sometimes refers to [`Ember.js`](https://github.com/emberjs/ember.js), the JavaScript framework, and other times refers to the [Ember CLI][ember-cli], the tool that you use to develop Ember applications, providing the development server, dependency management, deployment and testing tools, etc.  What we need to set up ahead of time is the Ember CLI; we'll be covering the details of the framework during the workshop.

## Installing the Ember CLI

The [Ember CLI][ember-cli] is written in JavaScript, and thus requires you to have Node.js, NPM and Bower installed.  There are two options for doing this; installing these programs locally or working in a cloud development environment.  We'll cover instructions on doing either of these things in the following tutorial.  If you're already familiar with Node and just need to know what to install, just check out the [dependency overview](#dependency-overview).  If you need to start from scratch, head over to the [Window](#windows-instructions), [OSX](#osx-instructions) or [Linux](#linux-instructions) depending on which operating system you use.  If you just can't get things going, feel free to get set up in a cloud-based environment; Nitrous.io is the only one that will work for this for free (trust me, I tried all of them) and they provide detailed instructions for working with Ember [here][nitrous-instructions].

> **Disclaimer:**   I **highly, highly, highly** recommending working locally -- it will save you a lot of frustration in the long run.  If you're running a Unix-based operating system, this shouldn't be a problem at all.  Windows users sometimes run into snags, but it's worth the effort to get it running on your computer.  If you have trouble, please [reach out to me](https://twitter.com/alexlafroscia) and I'm happy to help you get set up.

### Dependency Overview

If you're familiar with Node.js and the JavaScript community, and just need to know what to install, here's the run down.  Note that Bower and the Ember CLI should be installed *globally* with the `-g` flag:

```txt
Node:      0.12.X
NPM:       2.13.4 (other versions are probably fine too)
Bower:     1.6.5
ember-cli: 1.13.8
```

If you have all that, you're good to go! Just jump down to [setting up this project](#setting-up-this-project) to finish things up!

## Node, NPM and Global Dependencies

The following sections will guide you through the process of installing Node and some of the other global packages that we need to get started.  Head over to the appropriate section for your computer and follow along to get Node installed.  Once you've finished with those instructions, make sure to finish up with the [project set-up](#setting-up-this-project) so that you have everything you need to get started.

### OSX Instructions

The easiest way to get started with Node is to use the installer that they provide for you! You can find it [here][node-0-12-docs].  I make no promises about newer versions of Node working, but guarantee that that version (0.12.7) will work.

Once you have that installed, open up `Terminal.app` (you can find it using Spotlight, if you've never done so before) and run the following commands:

```bash
$ npm install -g bower@1.6.5
$ npm install -g ember-cli@1.13.8
```

### Windows Instructions

You can find the installer for Node [here](https://nodejs.org/download/release/v0.12.7/docs/); just click the `Install` button, run the installer and let it do it's thing.

Once you're finished, open up the command prompt (you can search for it from the `Start` menu) and then run the following commands:

```bash
$ npm install -g bower@1.6.5
$ npm install -g ember-cli@1.13.8
```

Once they're complete, you're good to move on to the [project setup](#setting-up-this-project).

### Linux Instructions

Node should be available through whatever package manager your linux distribution uses; if you're running Linux, you don't need my help with this.  Once you've got Node installed, just run the following to get Bower and Ember installed:

```bash
$ npm install -g bower@1.6.5
$ npm install -g ember-cli@1.13.8
```

## Setting up this Project

Now that we have Node, NPM and the Ember CLI installed, we're almost done.  [Clone this repository](https://help.github.com/articles/cloning-a-repository/) to your computer and then follow these steps:

```bash
$ cd path/to/this/repo
$ npm install
$ bower install
```

This will take a while; that's OK.  Once those commands finish, you'll be all set for the workshop!

[ember-cli]: https://github.com/ember-cli/ember-cli "Ember CLI Build Tool"
[nitrous-instructions]: https://community.nitrous.io/tutorials/getting-started-with-ember-cli
[node-0-12-docs]: https://nodejs.org/download/release/v0.12.7/docs/