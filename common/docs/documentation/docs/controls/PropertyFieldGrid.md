# PropertyFieldGrid control

This control generates a Grid Control .

**PropertyFieldGrid example usage**

![PropertyFieldGrid example](../assets/PropertyFieldGrid.png)

## How to use this control in your solutions

- Check that you installed the `@pnp/spfx-property-controls` dependency. Check out The [getting started](../../#getting-started) page for more information about installing the dependency.
- Import the following modules to your component:

```TypeScript
import { PropertyFieldGrid } from '@pnp/spfx-property-controls/lib/PropertyFieldGrid';
import { IItem } from '@pnp/spfx-property-controls/lib/propertyFields/propertyFieldGrid/grid/IItem';
```

- Create a new property for your web part, for example:

```TypeScript
export interface IPropertyControlsTestWebPartProps {
  gridItems: IItem[];
}
```

- Define the items to show in the grid. This example uses an icon from the `@fluentui/react-icons` package, which you have to install in your project:

```TypeScript
import { DocumentBulletListRegular } from '@fluentui/react-icons';

const gridItems: IItem[] = [
  {
    key: "1",
    icon: React.createElement(DocumentBulletListRegular),
    title: "File 1",
    description: "This is the first document"
  },
  {
    key: "2",
    icon: React.createElement(DocumentBulletListRegular),
    title: "File 2",
    description: "This is the second document"
  }
];
```

- Add the custom property control to the `groupFields` of the web part property pane configuration:

```TypeScript
PropertyFieldGrid('gridItems', {
  key: 'gridFieldId',
  label: 'Grid Items',
  items: gridItems,
  defaultSelectedItems: this.properties.gridItems,
  multiSelect: true,
  maxHeight: 500,
  className: 'gridClass',
  styles: { padding: 10 },
  isVisible: true,
  column1Label: 'File',
  column2Label: 'Location',
  onSelected: (items: IItem[]) => {
    console.log(items);
  }
})
```

## Implementation

The `PropertyFieldGrid` control can be configured with the following properties:

| Property | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| key | string | yes | An unique key that indicates the identity of this control. |
| items | IItem[] | yes | Items to show. |
| label | string | no | Label of the grid. |
| defaultSelectedItems | IItem[] | no | Items selected by default. |
| onSelected | (items: IItem[]) => void | no | Callback that receives the selected items when the selection changes. |
| multiSelect | boolean | no | Enables selection of multiple items. By default a single item can be selected. |
| isVisible | boolean | no | Indicates if the grid is visible. |
| maxHeight | number | no | Maximum height of the container in pixels. Default is 400. |
| styles | React.CSSProperties | no | Styles of the root container. |
| className | string | no | CSS class name of the root container. |
| column1Label | string | no | Label for the header of the first grid column. |
| column2Label | string | no | Label for the header of the second grid column. |

Interface `IItem`

| Property | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| key | string | yes | Unique key of the item. |
| icon | string \| JSX.Element | yes | Icon of the item. |
| title | string \| JSX.Element | yes | Title of the item. |
| description | string \| JSX.Element | yes | Description of the item. |

![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki/PropertyFieldGrid)
