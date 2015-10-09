### General notes

Rake command must be executed in application directory.   /srv/hydra/dul-hydra for staff and /srv/hydra/ddr-public for public.  The command must be executed in both directories if the alert is intended to displayed in both applications.

### Create an alert message

`rake ddr_alerts:create`

##### Parameters

`MESSAGE=` [Required] The text of the alert message.  Simple formatting can be added by embedded HTML tags.

`ACTIVE=` Whether the alert message is active or not.  Default value is `false`.  Any value other than `true` is equivalent to `false`.

### List alert messages

`rake ddr_alerts:list`

##### Parameters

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
