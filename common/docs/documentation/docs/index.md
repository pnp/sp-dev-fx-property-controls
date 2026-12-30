# Reusable property pane controls for the SharePoint Framework solutions ![](https://img.shields.io/npm/v/@pnp/spfx-property-controls.svg)

This repository provides developers with a set of reusable property pane controls that can be used in their SharePoint Framework (SPFx) solutions.

!!! attention
    To migrate from `v3` to `v4` follow this guide: [Migrating from V3](./guides/migrate-from-v3.md). If you are still using `v1`, start with [Migrating from V1](./guides/migrate-from-v1.md).

## Library Versions
Reference the table below to see what version to use in your project.

| Version | SPFx minimal dependency | Fluent UI (Office UI Fabric React) version | SharePoint Version | Comments |
| ------- | ----------------------- | ------------------------------------------ | ------------------ | -------- |
| `v4` | `1.24.1` | `8.106.4` | Online | The most current, actively maintained version of the library. Requires React 18. SPFx, React, ReactDOM and React typings are peer dependencies supplied by your project. |
| `v3` | `1.13.*` | `7.174.1`<br>`8.106.4` since `3.15.0` | Online | Use this version if your project is on an SPFx version earlier than `1.24.1`.<br>The latest version is `3.25.0`, based on SPFx `1.23.2` and React 17. |
| `v2` | `1.11.0` | `6.214.0` | Online | The version deprecated and not actively maintained.<br>We strongly recommend to update to a newer SPFx version and `v4` of Controls. |
| `v1` | `1.3.0` | `5.131.0` | On-Prem | The version is maintained for SharePoint On-Prem 2016 and 2019 implementations. Be aware that the controls might not work in solutions you're building for on-premises. As for on-premises solutions version `1.1.0` will get used. |

!!! attention
    If you are using `v3` of the Controls with SPFx `1.12.1` you will need to cast web part context to `any` to pass it to the controls.

## Getting started

### Installation

To get started you have to install the following dependency to your project: `@pnp/spfx-property-controls`.

Enter the following command to install the dependency to your project:

```
npm install @pnp/spfx-property-controls --save --save-exact
```

This installs `v4`, which requires SPFx `1.24.1` or later and React 18. If your project uses an earlier SPFx version, install `v3` instead:

```
npm install @pnp/spfx-property-controls@3 --save --save-exact
```

### Configuration

!!! note
    Since `v1.7.0` the localized resource path will automatically be configured during the dependency installing.

Once the package is installed, you will have to configure the resource file of the property controls to be used in your project. You can do this by opening the `config/config.json` and adding the following line to the `localizedResources` property:

```json
"PropertyControlStrings": "node_modules/@pnp/spfx-property-controls/lib/loc/{locale}.js"
```

## Telemetry

All controls gather telemetry to verify the usage. Only the name of the control and related data gets captured. 

> More information about the service that we are using for this can be found here: [PnP Telemetry Proxy](https://github.com/pnp/telemetry-proxy-node).

Since version `1.17.0` it is possible to opt-out of the telemetry by adding the following code to your web part:

```typescript
import PnPTelemetry from "@pnp/telemetry-js";
...
const telemetry = PnPTelemetry.getInstance();
telemetry.optOut();
```

## Controls

The following controls are currently available:

- [PropertyFieldBrandFontPicker](./controls/PropertyFieldBrandFontPicker) (Property pane Brand Center font selector)
- [PropertyFieldButton](./controls/PropertyFieldButton) (Property pane Button)
- [PropertyFieldCodeEditor](./controls/PropertyFieldCodeEditor) (Property pane code editor)
- [PropertyFieldCollectionData](./controls/PropertyFieldCollectionData) (Property pane collection data editor)
- [PropertyFieldColorPicker](./controls/PropertyFieldColorPicker) (Property pane color picker)
- [PropertyFieldColumnPicker](./controls/PropertyFieldColumnPicker) (Property pane list column picker)
- [PropertyFieldContentTypePicker](./controls/PropertyFieldContentTypePicker) (Property pane content type picker)
- [PropertyFieldDateTimePicker](./controls/PropertyFieldDateTimePicker) (Property pane date and time selector)
- [PropertyFieldEditableComboBox](./controls/PropertyFieldEditableComboBox) (Property pane combo box that allows adding new options)
- [PropertyFieldFilePicker](./controls/PropertyFieldFilePicker) (Property pane file picker)
- [PropertyFieldFolderPicker](./controls/PropertyFieldFolderPicker) (Property pane folder picker)
- [PropertyFieldGrid](./controls/PropertyFieldGrid) (Property pane Grid control)
- [PropertyFieldGuid](./controls/PropertyFieldGuid) (Property pane GUID editor)
- [PropertyFieldIconPicker](./controls/PropertyFieldIconPicker) (Property pane icon picker)
- [PropertyFieldListPicker](./controls/PropertyFieldListPicker) (Property pane list selector)
- [PropertyFieldMessage](./controls/PropertyFieldMessage) (Property pane message)
- [PropertyFieldMonacoEditor](./controls/PropertyFieldMonacoEditor) (Property pane Monaco Editor)
- [PropertyFieldMultiSelect](./controls/PropertyFieldMultiSelect) (Property pane multi select dropdown)
- [PropertyFieldNumber](./controls/PropertyFieldNumber) (Property pane number editor)
- [PropertyFieldOrder](./controls/PropertyFieldOrder) (Property pane ordered list editor)
- [PropertyFieldPassword](./controls/PropertyFieldPassword) (Property pane password editor)
- [PropertyFieldPeoplePicker](./controls/PropertyFieldPeoplePicker) (Property pane people / group selector)
- [PropertyFieldRoleDefinitionPicker](./controls/PropertyFieldRoleDefinitionPicker) (Property pane role definition picker)
- [PropertyFieldSearch](./controls/PropertyFieldSearch) (Property pane search box)
- [PropertyFieldSitePicker](./controls/PropertyFieldSitePicker) (Property pane site selector)
- [PropertyFieldSpinButton](./controls/PropertyFieldSpinButton) (Property pane spin button)
- [PropertyFieldSpinner](./controls/PropertyFieldSpinner) (Property pane spinner)
- [PropertyFieldSwatchColorPicker](./controls/PropertyFieldSwatchColorPicker) (Property pane color selector)
- [PropertyFieldTeamPicker](./controls/PropertyFieldTeamPicker) (Property pane team selector)
- [PropertyFieldTermPicker](./controls/PropertyFieldTermPicker) (Property pane managed metadata term selector)
- [PropertyFieldEnterpriseTermPicker](./controls/PropertyFieldEnterpriseTermPicker) (Property pane managed metadata term selector for enterprise scenarios)
- [PropertyFieldViewPicker](./controls/PropertyFieldViewPicker) (Property pane view selector)
- [PropertyPaneMarkdownContent](./controls/PropertyPaneMarkdownContent) (Property pane markdown content)
- [PropertyPanePalettePicker](./controls/PropertyPanePalettePicker) (Property pane color palette picker)
- [PropertyPanePropertyEditor](./controls/PropertyPanePropertyEditor) (Property pane control that allows raw editing, export and import of webpart properties)
- [PropertyPaneWebPartInformation](./controls/PropertyPaneWebPartInformation) (Property pane webpart information panel)

The following controls are extended controls that show a callout next to the label

- [PropertyFieldButtonWithCallout](./controls/PropertyFieldButtonWithCallout) (Property button field with callout)
- [PropertyFieldCheckboxWithCallout](./controls/PropertyFieldCheckboxWithCallout) (Property checkbox field with callout)
- [PropertyFieldChoiceGroupWithCallout](./controls/PropertyFieldChoiceGroupWithCallout) (Property choice group field with callout)
- [PropertyFieldDropdownWithCallout](./controls/PropertyFieldDropdownWithCallout) (Property dropdown field with callout)
- [PropertyFieldLabelWithCallout](./controls/PropertyFieldLabelWithCallout) (Property label field with callout)
- [PropertyFieldLinkWithCallout](./controls/PropertyFieldLinkWithCallout) (Property link field with callout)
- [PropertyFieldSliderWithCallout](./controls/PropertyFieldSliderWithCallout) (Property slider field with callout)
- [PropertyFieldTextWithCallout](./controls/PropertyFieldTextWithCallout) (Property text field with callout)
- [PropertyFieldToggleWithCallout](./controls/PropertyFieldToggleWithCallout) (Property toggle field with callout)

![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki)
