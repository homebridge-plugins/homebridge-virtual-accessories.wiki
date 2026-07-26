<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Updating to Node.js 24.x](#updating-to-nodejs-240-or-newer)
  - [Updating manually](#updating-manually)
  - [Updating Docker](#updating-docker)
</details>

## <!-- Thin separator line -->

### Updating to Node.js 24.0 or newer

Virtual Accessories For Homebridge has dependencies on platform-native libraries, which get compiled for that particular platform at install time. The original `raw-socket` library appears to have being abandoned and not compatible with Node.js 24.0 or newer. To ensure that the plugin still runs with the latest versions of Node.js, it was migrated from `raw-socket` to the platform-native library `@justjam2013/raw-socket`, which is backward compatible with Node.js 18.x, 20.x, and 22.x. However you will need to make some small changes to ensure that the new library is compiled for the version of Node.js that you are using.

### Updating manually

If you manually upgrade the Node.js version that Homebridge is running on, you will need to ensure that the platform-native library `@justjam2013/raw-socket` is also updated. The first step is a one-time to clear out old libraries:

```
npm uninstall raw-socket
npm uninstall @justjam2013/raw-socket
```

Now update to Node.js 24.0 or newer (and NPM if needed). _**Before restarting HomeBridge ...**_

First verify that you have the correct versions installed:

```
node --version    <--- should be v24.11.0 or higher
npm --version     <--- should be 11.6.1 or higher
```
If `node --version` does not display v24.x, then there is an issue with how Node is installed on your system and you will need to figure out why there is a discrepancy. There are multiple ways that Node could have been installed (direct download from `nodejs.org`, using `Homebrew`, or using `nvm`), so you will need to make sure that you have only one version installed.

Then rebuild the native library:

```
npm rebuild @justjam2013/raw-socket --update-binary
```

Now you can restart HomeBridge, with the native library built against Node v24.x.

### Updating Docker

If you are installing Virtual Accessories For Homebridge in the Homebridge Docker image, the new image will have the correct versions of Node.js and NPM. However you will need to ensure that the platform-native library `@justjam2013/raw-socket` is also updated. The first step is a one-time to clear out old libraries:

```
npm uninstall raw-socket
npm uninstall @justjam2013/raw-socket
```

Then you will need to remove the following lines in your `config/startup.sh`, if present:

```
npm uninstall raw-socket
npm install raw-socket
```

Finally add the following to your `config/startup.sh`:

```
npm rebuild @justjam2013/raw-socket --update-binary
```
