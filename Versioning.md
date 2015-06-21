All BulletML definitions may optionally specify a version of the spec to target. If no version is specified, the latest version is used.

It is recommended that you always specify at least the major version that your BulletML definition is meant to run against to preserve legacy behaviour that may be changed by newer versions of the library.

## Scheme

The `version` attribute of the `bulletml` node should be either a major version `X` or a major.minor version `X.Y`.

The major version increments every time a change is introduced that would cause existing patterns to execute differently. For example, a pattern that behaves in a certain way on version `2` may not necessarily behave the same way on version `3`.

The minor version increments whenever new behaviour is introduced that preserves backwards compatibility. For example, a pattern that behaves in a certain way on version `2.0` is guaranteed to behave the exact same way on version `2.1`.

When just the major version is specified, the latest minor version supported by the library will be used. For example, a library that supports version `2.1` running a document marked as version `2` will use the version `2.1` spec. However, if the document was instead marked explicitly as version `2.0`, then the library will fall back to version `2.0` behaviour.

It is an error to use a document specifying a newer version than of that supported by the library on hand.