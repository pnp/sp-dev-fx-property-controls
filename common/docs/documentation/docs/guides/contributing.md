# Contribution guidelines

We appreciate that you're interested in helping with moving the project forward. Before you submit your first PR, please read the following guide. We'd hate to see you work on something that someone else is already working on, something that we agreed not to do or something that doesn't match the project.

Sharing is caring!

## Set up your development environment

The repository is a [Rush](https://rushjs.io/) monorepo. Follow [Minimal Path to Awesome](./mpa.md) to install the dependencies, build the packages and run the test web part.

| Folder | Content |
| ---- | ---- |
| `libraries/spfx-property-controls` | The published `@pnp/spfx-property-controls` library: controls, shared services and localization |
| `apps/property-controls-tests` | Private SPFx web part to try out the controls. It is not published |
| `common/docs/documentation` | This documentation |
| `common/config/rush` | Rush configuration and the shared `pnpm-lock.yaml` |

## You have an idea for a new control

Awesome! Good ideas are invaluable for every product. Before you start hacking away, please check if there is no similar idea already listed in the [issue list](https://github.com/pnp/sp-dev-fx-property-controls/issues). If not, please create a new issue describing your idea. Once we agree on the feature scope and architecture, the feature will be ready for building. Don't hesitate to mention in the issue if you'd like to build the feature yourself.

When building a new control:

- add the control to `libraries/spfx-property-controls/src/propertyFields`, and an entry point for it to `libraries/spfx-property-controls/src`, for example `PropertyFieldNumber.ts`
- add it to the test web part in `apps/property-controls-tests/src` so that everyone can test it out. Import it from `@pnp/spfx-property-controls/lib/...`, not with a relative path
- add a documentation page to `common/docs/documentation/docs/controls`, and link it in `docs/index.md` and `mkdocs.yml`

## You have a suggestion for improving an existing control

Nothing is perfect. If you have an idea how to improve an existing control, let us know by submitting an issue in the [issue list](https://github.com/pnp/sp-dev-fx-property-controls/issues). Some things are done for a reason, but some are not. Let's discuss what you think and see how the project could be improved for everyone.

## You've found a bug

Bugs happen. When you find a bug, please have a look at the [issue list](https://github.com/pnp/sp-dev-fx-property-controls/issues) if a similar bug has already been logged. If not, let us know what doesn't work and how we can reproduce it. If we can't reproduce your bug, we will ask you for clarification, which will only make it longer to fix it.

## Fixing typos

Typos are embarrassing! Most PR's that fix typos will be accepted immediately. In order to make it easier to review the PR, please narrow the focus instead of sending a huge PR of fixes.

## Tips

Before contributing:

- ensure that the **dev** branch on your fork is in sync with the original **sp-dev-fx-property-controls** repository

```bash
# assuming you are in the folder of your locally cloned fork....
git checkout dev

# assuming you have a remote named `upstream` pointing to the official **sp-dev-fx-property-controls** repo
git fetch upstream

# update your local dev to be a mirror of what's in the main repo
git pull --rebase upstream dev
```

- create a feature branch for your change. If you'll get stuck on an issue or merging your PR will take a while, this will allow you to have a clean dev branch that you can use for contributing other changes
 
```bash
git checkout -b my-contribution
```

## DO's & DON'Ts

- **DO** follow the same project and test structure as the existing project.
- **DO** include tests when adding new functionality and features. When fixing bugs, start with adding a test that highlights how the current behavior is broken.
- **DO** update the documentation page of a control when you change its properties.
- **DO** keep discussions focused. When a new or related topic comes up it's often better to create new issue than to side track the conversation.
- **DO NOT** install packages with `npm`, `pnpm` or `yarn` directly. Use Rush, as described in [Minimal Path to Awesome](./mpa.md#update-dependencies).
- **DO NOT** add SPFx, React or ReactDOM to the `dependencies` of the library. They have to stay in `peerDependencies`, with matching `devDependencies`.
- **DO NOT** submit PR's for coding style changes.
- **DO NOT** surprise us with big PR's. Instead file an issue & start a discussion so we can agree on a direction before you invest a large amount of time.
- **DO NOT** commit code you didn't write.
- **DO NOT** submit PR's that refactor existing code without a discussion first.

![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki/contributing)
