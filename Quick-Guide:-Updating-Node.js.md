<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Updating Node.js](#updating-nodejs)
  - [Versions of NPM reqired by Node.js 18 through Node.js 24](#versions-of-npm-reqired-by-nodejs-18-through-nodejs-24)
  - [How to determine the currently installed Node.js version](#how-to-determine-the-currently-installed-nodejs-version)
  - [How to determine then currently installed NPM version](#how-to-determine-then-currently-installed-npm-version)
  - [How to update MPM](#how-to-update-mpm)
</details>

## <!-- Thin separator line -->

### Updating Node.js

If your Homebridge instance is running inside the Homebridge Docker image and you are **not manually updating** the Node.js version, you can skip this section. If your Homebridge instance is running on any other platform or you are manually updating the Node.js version in your Homebridge Docker image, you will also need to ensure that you have the required version of NPM for your installed Node.js version.

The following is a quick reference for upgrading NPM, not an exhaustive guide. If you have any issues with upgrading NPM, please refer to the official [npm docs](https://docs.npmjs.com/try-the-latest-stable-version-of-npm).

### Versions of NPM reqired by Node.js 18 through Node.js 24

Node.js | NPM
--- | ---
18.x | 10.x
20.x | 10.x
22.x | 10.x
24.x | 11.x

### How to determine the currently installed Node.js version

```node -v```

or

```node --version```

### How to determine then currently installed NPM version

```npm -v```

### How to update MPM

```npm install -g npm```

Please note that this command will remove your current version of `npm`. Make sure to use `sudo npm install -g npm` if on a Mac.

You can also update all outdated local packages by doing `npm update` without any arguments, or global packages by doing `npm update -g`.

Occasionally, the version of npm will progress such that the current version cannot be properly installed with the version that you have installed already. (Consider, if there is ever a bug in the update command.) In those cases, you can do this:

```curl https://www.npmjs.com/install.sh | sh```
