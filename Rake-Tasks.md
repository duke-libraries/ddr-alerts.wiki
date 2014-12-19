#### A word about "CONTEXT"

The `CONTEXT` parameter indicates the context(s) to which the alert message is applicable.  The recognized values are
- ddr : The staff application context (i.e., ddr.lib.duke.edu)
- repository : The public application context (i.e., repository.lib.duke.edu)

Each message must have at least one context but can have more than one. When specifying more than one context, the contexts are separated with a semi-colon (;) ... e.g. CONTEXT='ddr;repository')

### Create an alert message

`rake ddr_alerts:create`

##### Parameters

`CONTEXT=` [Required] The context(s) for which the alert message is being created.

`MESSAGE=` [Required] The text of the alert message.  Simple formatting can be added by embedded HTML tags.

`ACTIVE=` Whether the alert message is active or not.  Default value is `false`.  Any value other than `true` is equivalent to `false`.

### List alert messages

`rake ddr_alerts:list`

##### Parameters

`CONTEXT=` The context(s) for which alert messages are to be listed.  If omitted, will list messages for all contexts.

`ACTIVE=` Whether to list only active alert messages or not.  Default value is `false`; i.e., all alert messages will be listed.  Any value other than `true` is equivalent to `false`.

### Activate an alert message

`rake ddr_alerts:activate`

##### Parameters

`MESSAGE_ID=` [Required] The (database) ID of the alert message to be activated.  Must be an integer.  Message ID's are displayed as the first data element (minus the enclosing brackets) of each alert message in the output `ddr_alerts:list`.

### De-activate an alert message

`rake ddr_alerts:deactivate`

##### Parameters

`MESSAGE_ID=` [Required] The (database) ID of the alert message to be de-activated.  Must be an integer.  Message ID's are displayed as the first data element (minus the enclosing brackets) of each alert message in the output `ddr_alerts:list`.

### Delete an alert message

`rake ddr_alerts:delete`

##### Parameters

`MESSAGE_ID=` [Required] The (database) ID of the alert message to be deleted.  Must be an integer.  Message ID's are displayed as the first data element (minus the enclosing brackets) of each alert message in the output `ddr_alerts:list`.
