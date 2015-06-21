# Contents

**Root**
* [`bulletml`](#bulletml)

**Top level**
* [`action`](#action)
* [`fire`](#fire)
* [`bullet`](#bullet)

**Tasks**
* [`accel`](#accel)
* [`action`](#action) / [`actionRef`](#actionRef)
* [`changeDirection`](#changeDirection)
* [`changeSpeed`](#changeSpeed)
* [`fire`](#fire) / [`fireRef`](#fireRef)
* [`repeat`](#repeat)
* [`vanish`](#vanish)
* [`wait`](#wait)

**Data**
* [`direction`](#direction)
* [`speed`](#speed)
* [`param`](#param)
* [`bullet`](#bullet) / [`bulletRef`](#bulletRef)
* [Expression](#Expression)

## `bulletml`

**Introduced:** 1.0

Root element for a BulletML definition. Use the `version` attribute to specify which version of the spec to run the document against.

Accepts `action`, `fire` and `bullet` as child elements. These _must_ be labelled when used as a top level node.

**Attributes:**

Name | Description | Required | Default
---|---|---|---
version | The version of Tamago this document targets. See [[Versioning]] for more information about how this works. | No | Latest version supported by the library.

**Child elements:**

Element | Description | Occurences
---|---|---|---
[action](#action) | Defines tasks to run. `action` nodes must be labelled when used at the top level. Defining an `action` node allows reuse in the rest of the document using `actionRef`.<br/><br/>By convention, the entry point is the `action` node labelled `top`, but this is not required. | Zero or more.
[fire](#fire) | Defines a `fire` task. `fire` nodes must be labelled when used at the top level. Defining a `fire` node allows reuse in the rest of the document using `fireRef`. | Zero or more.
[bullet](#bullet) | Defines a bullet. `bullet` nodes must be labelled when used at the top level. Defining a `bullet` node allows reuse in the rest of the document using `bulletRef`. | Zero or more.

## `action`
**Introduced** 1.0

**Attributes**

Name | Description | Required | Default
---|---|---|---
label | The name of this action. See [actionRef](#actionRef). | No | null

**Child elements**