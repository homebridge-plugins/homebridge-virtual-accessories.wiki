<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Updating to Node.js 24.x](#updating-to-nodejs-24x)
  - [Updating manually](#updating-manually)
  - [Updating Docker](#updating-docker)
</details>

## <!-- Thin separator line -->

### Updating to Node.js 24.x

Virtual Accessories For Homebridge has dependencies on platform-native libraries, which get compiled for that particular platform at install time. The original `raw-socket` library appears to have being abandoned and not compatible with Node.js 24.x. To ensure that the plugin still runs with the latest versions of Node.js, it was migrated from `raw-socket` to the platform-native library `@justjam2013/raw-socket`, which is backward compatible with Node.js 18.x, 20.x, and 22.x. However you will need to make some small changes to ensure that the new library is compiled for version of Node.js that you are using.

### Updating manually

If you manually upgrade the Node.js version that Homebridge is running on, you will need to ensure that the platform-native library `@justjam2013/raw-socket` is also updated. The first step is a one-time to clear out old libraries:

```
npm uninstall raw-socket
npm uninstall @justjam2013/raw-socket
```

Now update to Node.js 24 (and NPM if needed). Verify the versions:

```
node --version    <--- should be v24.11.0 or higher
npm --version     <--- should be 11.6.1 or higher
```

After updating Node.js (and NPM if needed), run the following commands before restarting Homebridge:

```
npm uninstall @justjam2013/raw-socket
npm install @justjam2013/raw-socket
```

### Updating Docker

If you are installing Virtual Accessories For Homebridge in the Homebridge Docker image, the new image will have the correct versions of Node.js and NPM. However you will need to ensure that the platform-native library `@justjam2013/raw-socket` is also updated. The first step is a one-time to clear out old libraries:

```
npm uninstall raw-socket
npm uninstall @justjam2013/raw-socket
```

Then you will need to replace the following lines in your `config/startup.sh`:

```
npm uninstall raw-socket
npm install raw-socket
```

with the following:

```
npm uninstall @justjam2013/raw-socket
npm install @justjam2013/raw-socket
```
