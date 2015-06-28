**Note: the library is currently still a work in progress.** Breaking changes may be introduced until version 1.0.0 is released.

All BulletML definitions may optionally specify a version of the spec to target. If no version is specified, the latest version is used.

It is recommended that you always specify the version that your BulletML definition is meant to run against to preserve legacy behaviour that may be changed by newer versions of the library.

## Scheme

The `version` attribute of the `bulletml` node is any positive integer counting from 0.

The version increments every time a change is introduced that would cause existing patterns to execute differently or when new behaviour is introduced. By specifying a specific version, a pattern is guaranteed to have the same behaviour regardless of the version of the library being used.

It is an error to use a document specifying a newer version than of that supported by the library on hand.