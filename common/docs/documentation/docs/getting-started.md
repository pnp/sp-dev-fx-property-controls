# Getting started

## Installation

To get started you have to install the following dependency to your project: `@pnp/spfx-property-controls`.

Enter the following command to install the dependency to your project:

```
npm install @pnp/spfx-property-controls --save --save-exact
```

This installs `v4`, which requires SPFx `1.24.1` or later and React 18. See the [library versions](./index.md#library-versions) to find the version for an earlier SPFx version, and [Migrating from V3](./guides/migrate-from-v3.md) if you are upgrading.

## Configuration

Once the package is installed, you will have to configure the resource file of the property controls to be used in your project. You can do this by opening the `config/config.json` and adding the following line to the `localizedResources` property:

```json
"PropertyControlStrings": "./node_modules/@pnp/spfx-property-controls/lib/loc/{locale}.js"
```

## Next Steps

Once you installed the dependency you can start using the controls in your solution. Go to the documentation homepage to get an overview of all the available controls: [home](./).

![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki/GettingStarted)
