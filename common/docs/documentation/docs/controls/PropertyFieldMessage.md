# PropertyFieldMessage control

This control generates a Message Bar that will show messages  .

**PropertyFieldMessage example usage**

![PropertyFieldMessage example](../assets/message.png)

## How to use this control in your solutions

- Check that you installed the `@pnp/spfx-property-controls` dependency. Check out The [getting started](../../#getting-started) page for more information about installing the dependency.
- Import the following modules to your component:

```TypeScript
import { PropertyFieldMessage} from '@pnp/spfx-property-controls/lib/PropertyFieldMessage';
import { MessageBarType } from '@fluentui/react/lib/MessageBar';
```

- Add the custom property control to the `groupFields` of the web part property pane configuration:

```TypeScript
 PropertyFieldMessage("", {
      key: "MessageKey",
      text: "Something went wrong... try later.",
      messageType: MessageBarType.error,
      isVisible: true
  })
```



## Implementation

The `PropertyFieldMessage` control can be configured with the following properties:


| Property | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| key | string | yes | An unique key that indicates the identity of this control. |
| text | string | yes | Message Text |
| messageType | MessageBarType | yes | type of message  |
| multiline | boolean | no | Indicate if message is multiline |
| truncate | boolean | no | Indicate if the message text is truncated when it doesn't fit |
| className | string | no | css ClassName |
| isVisible | boolean | yes | Indicate if message is visible |



![](https://telemetry.sharepointpnp.com/sp-dev-fx-property-controls/wiki/PropertyFieldMessage)
