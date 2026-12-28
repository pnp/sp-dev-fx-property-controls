# Migrating from v3 to v4

v4 moves the library to SharePoint Framework (SPFx) 1.24.1 and React 18. The controls, their properties and the import paths are the same as in `3.25.0`, so most of the work is upgrading your SPFx project, not changing how you use the controls.

If we missed something, please let us know in the [issue list](https://github.com/pnp/sp-dev-fx-property-controls/issues) so we can update the guide. Thanks!

!!! attention
    If your project has to stay on an SPFx version earlier than 1.24.1 or on React 17, stay on `v3`.

## What changed

| | v3 (`3.25.0`) | v4 |
| ---- | ---- | ---- |
| SPFx | `1.23.2` | `1.24.1` or later, below `2.0.0` |
| React and ReactDOM | `17.0.1` | `18.3.1` or later, below `19.0.0` |
| `@types/react` | `17.0.45` | `18.2.79` or later, below `19.0.0` |
| `@types/react-dom` | `17.0.17` | `18.2.25` or later, below `19.0.0` |
| Fluent UI (`@fluentui/react`) | `8.106.4` | `8.106.4` |
| Node.js | 22 (`22.14.0` or later) | 22 (`22.14.0` or later), 24 or 26 |
| SPFx, React, ReactDOM and React typings | Dependencies of the library | Peer dependencies, supplied by your project |

## Upgrade steps

### 1. Update to the latest v3 first

If you are using a version earlier than `3.25.0`, update to it before moving to v4. This separates the changes that v3 introduced over time from the v4 upgrade. The two that are most likely to affect your code are:

- `3.15.0` moved the library from Fluent UI 7 to Fluent UI 8 (`@fluentui/react`). Replace your `office-ui-fabric-react` imports with `@fluentui/react`.
- `3.23.0` removed the dependency on PnPjs. If your own code uses `@pnp/sp` or other PnPjs packages, add them to your project's `package.json`.

### 2. Upgrade your project to SPFx 1.24.1 and React 18

The easiest way to get the list of required changes is the [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/cmd/spfx/project/project-upgrade/) `spfx project upgrade` command.

After the upgrade, a web part project should contain at least the following versions. Use the same version for all `@microsoft/sp-*` packages:

```json
"dependencies": {
  "@fluentui/react": "^8.106.4",
  "@microsoft/sp-adaptive-card-extension-base": "1.24.1",
  "@microsoft/sp-component-base": "1.24.1",
  "@microsoft/sp-core-library": "1.24.1",
  "@microsoft/sp-http": "1.24.1",
  "@microsoft/sp-lodash-subset": "1.24.1",
  "@microsoft/sp-office-ui-fabric-core": "1.24.1",
  "@microsoft/sp-property-pane": "1.24.1",
  "@microsoft/sp-webpart-base": "1.24.1",
  "react": "18.3.1",
  "react-dom": "18.3.1"
},
"devDependencies": {
  "@types/react": "18.2.79",
  "@types/react-dom": "18.2.25"
}
```

!!! note
    The default SPFx web part template doesn't include `@microsoft/sp-http` and `@microsoft/sp-adaptive-card-extension-base`. Add both explicitly. Otherwise npm picks the version for you, and a newer `@microsoft/sp-adaptive-card-extension-base` brings its own copies of other SPFx packages into `node_modules`.

### 3. Install v4

```bash
npm install @pnp/spfx-property-controls@4 --save --save-exact
```

If you already use v3, `PropertyControlStrings` is configured in `config/config.json` and stays the same:

```json
"PropertyControlStrings": "node_modules/@pnp/spfx-property-controls/lib/loc/{locale}.js"
```

### 4. Update your own code for React 18

The controls don't require changes in the property pane configuration. For example, this import and all the other `@pnp/spfx-property-controls/lib/...` imports remain valid:

```TypeScript
import { PropertyFieldListPicker } from '@pnp/spfx-property-controls/lib/PropertyFieldListPicker';
```

Your own components may need changes because of the React 18 typings:

- `React.FC` no longer adds `children` to the props. Declare it if your component uses it:

```TypeScript
export interface IMyComponentProps {
  children?: React.ReactNode;
}
```

- `React.SFC` has been removed. Use `React.FC`.

React 18 also replaces `ReactDom.render` with `createRoot`. The SPFx 1.24.1 web part template uses it as follows:

```TypeScript
import { createRoot, type Root } from 'react-dom/client';

export default class MyWebPart extends BaseClientSideWebPart<IMyWebPartProps> {
  private _root: Root | undefined;

  public render(): void {
    if (!this._root) {
      this._root = createRoot(this.domElement);
    }

    this._root.render(React.createElement(MyComponent));
  }

  protected onDispose(): void {
    this._root?.unmount();
    this._root = undefined;
  }
}
```

Using `createRoot` in your web part is not a requirement of the property controls. `ReactDom.render` still works in React 18, but it is deprecated. See the [React 18 upgrade guide](https://react.dev/blog/2022/03/08/react-18-upgrade-guide) for the other changes.

### 5. Build and test

Build the solution, then open the property pane of your web parts on a SharePoint page and check the controls you use.

## Troubleshooting

### npm install fails with `ERESOLVE`

```text
npm error peer @microsoft/sp-component-base@">=1.24.1 <2.0.0" from @pnp/spfx-property-controls@4.0.0
```

The project still uses an SPFx, React or React typings version that v4 doesn't support. Compare your `package.json` with the versions in [step 2](#2-upgrade-your-project-to-spfx-1241-and-react-18). Don't use `--force` or `--legacy-peer-deps` to get past the error: npm then installs a combination that is not supported.

### `context: this.context` causes a TypeScript error

This can happen when `node_modules` contains several versions of the same SPFx package. Run the following command and make sure that your project and `@pnp/spfx-property-controls` resolve to the same versions:

```bash
npm ls @microsoft/sp-core-library @microsoft/sp-component-base
```

### The console shows a `ReactDOM.render is no longer supported in React 18` warning

The property controls still use `ReactDOM.render` to render themselves in the property pane. React shows the warning in development builds only, and the controls keep working. You don't need to change anything in your project.

![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki/MigrateFromV3)
