#### A word about "CONTEXT"

The `CONTEXT` parameter indicates the context(s) to which the alert message is applicable.  The recognized values are
- ddr : The staff application context (i.e., ddr.lib.duke.edu)
- repository : The public application context (i.e., repository.lib.duke.edu)

Each message must have at least one context but can have more than one. When specifying more than one context, the contexts are separated with a semi-colon (;) ... e.g. CONTEXT='ddr;repository')

### Create an alert message

`rake ddr_alerts:create`

##### Parameters

`CONTEXT=` [Required] 'ddr' or 'repository' or 'dd

### List alert messages

`rake ddr_alerts:list`

### Activate an alert message

`rake ddr_alerts:activate`

### De-activate an alert message

`rake ddr_alerts:deactivate`

### Delete an alert message

`rake ddr_alerts:delete`