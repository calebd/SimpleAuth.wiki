# Twitter

The Twitter provider currently comes in two flavors: system and web. Both providers require `consumer_key` and `consumer_secret` to be present.

## System

The system provider interacts with `Accounts.framework` and `Social.framework` to provide authentication. If multiple accounts are present, it creates a `UIActionSheet` and passes it to the block specified by `SimpleAuthPresentInterfaceBlockKey`. By default, that block shows the action sheet on `[[[UIApplication sharedApplication] delegate] window]`