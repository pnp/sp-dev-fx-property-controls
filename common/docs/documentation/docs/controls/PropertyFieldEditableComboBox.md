# PropertyFieldEditableComboBox control

This control generates a combo box that allows the user to select one of the provided options or to type a new value. A new value is added to the list of options and selected.

## How to use this control in your solutions

1. Check that you installed the `@pnp/spfx-property-controls` dependency. Check out The [getting started](../../#getting-started) page for more information about installing the dependency.
2. Import the following modules to your component:

```TypeScript
import { PropertyFieldEditableComboBox } from '@pnp/spfx-property-controls/lib/PropertyFieldEditableComboBox';
```

3. Create new properties for your web part, for example:

```TypeScript
export interface IPropertyControlsTestWebPartProps {
  fruit: string; // Stores the text of the selected option
  customFruits: string[]; // Stores the options added by the user
}
```

4. Add the custom property control to the `groupFields` of the web part property pane configuration:

```TypeScript
PropertyFieldEditableComboBox('fruit', {
  key: 'editableComboBoxFieldId',
  label: 'Select or type a fruit',
  disabled: false,
  options: [
    { key: 'Apples', text: 'Apples' },
    { key: 'Oranges', text: 'Oranges' },
    ...(this.properties.customFruits || []).map((fruit: string) => ({ key: fruit, text: fruit }))
  ],
  selectedText: this.properties.fruit,
  maxFillInLength: 50,
  showTooltip: true,
  tooltipText: 'Select a fruit from the list or type a new one',
  onPropertyChange: this.onPropertyPaneFieldChanged,
  onOptionAdded: (text: string) => {
    this.properties.customFruits = [...(this.properties.customFruits || []), text];
  },
  properties: this.properties
})
```

The control doesn't store the options added by the user. Use `onOptionAdded` to save them, as in the example above, if they should be available the next time the property pane is opened.

## Implementation

The `PropertyFieldEditableComboBox` control can be configured with the following properties:

| Property | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| key | string | yes | An unique key that indicates the identity of this control. |
| label | string | yes | Property field label displayed on top. |
| disabled | boolean | yes | Specify if the control needs to be disabled. |
| options | IComboBoxOption[] | yes | The initial list of options. `IComboBoxOption` is exported by `@fluentui/react`. |
| selectedText | string | yes | The `text` of the option selected by default. |
| maxFillInLength | number \| undefined | yes | Maximum number of characters that the user can type. Set it to `undefined` to allow any length. |
| showTooltip | boolean | yes | Specify if an info icon with a tooltip is displayed next to the label. |
| tooltipText | string | yes | The text of the tooltip. It is only used when `showTooltip` is set to `true`. |
| onPropertyChange | function | yes | Defines a onPropertyChange function to raise when the selected value changes. The new value is the `text` of the option, not its `key`. |
| onOptionAdded | (text: string) => void | yes | Callback that is called when the user adds a new option. |
| properties | any | yes | Parent web part properties, this object is used to update the property value. |

![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki/PropertyFieldEditableComboBox)
