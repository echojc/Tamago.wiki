**Root**
* [`bulletml`](#bulletml)

**Top level**
* [`action`](#action)
* [`fire`](#fire)
* [`bullet`](#bullet)

**Tasks**
* [`accel`](#accel)
* [`action`](#action) / [`actionRef`](#actionref)
* [`changeDirection`](#changedirection)
* [`changeSpeed`](#changespeed)
* [`fire`](#fire) / [`fireRef`](#fireref)
* [`repeat`](#repeat)
* [`vanish`](#vanish)
* [`wait`](#wait)

**Data**
* [`bullet`](#bullet) / [`bulletRef`](#bulletref)
* [`direction`](#direction)
* [`speed`](#speed) / [`horizontal`](#speed) / [`vertical`](#speed)
* [`term`](#term)
* [`times`](#times)
* [`param`](#param)
* [[Expression]]

## `bulletml`

**Introduced:** 1.0

Root element for a BulletML definition. Use the `version` attribute to specify which version of the spec to run the document against.

Accepts `action`, `fire` and `bullet` as child elements. These _must_ be labelled when used as a top level node.

**Attributes:**

Name | Description | Required | Default
---|---|---|---
version | The version of Tamago this document targets. See [[Versioning]] for more information about how this works. | No | Latest version supported by the library.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[action](#action) | Defines tasks to run. `action` nodes must be labelled when used at the top level. Defining an `action` node allows reuse in the rest of the document using `actionRef`.<br/><br/>By convention, the entry point is the `action` node labelled `top`, but this is not required. | Zero or more.
[fire](#fire) | Defines a `fire` task. `fire` nodes must be labelled when used at the top level. Defining a `fire` node allows reuse in the rest of the document using `fireRef`. | Zero or more.
[bullet](#bullet) | Defines a bullet. `bullet` nodes must be labelled when used at the top level. Defining a `bullet` node allows reuse in the rest of the document using `bulletRef`. | Zero or more.

## `action`
**Introduced** 1.0

Defines a sequential list of tasks to run. `action`s are always associated with a bullet.

All tasks are run in sequential order, but each task runs independently. Take a look at this definition:

    <action>
      <changeDirection>
        <direction>10</direction>
        <term>20</term>
      </changeDirection>
      <changeSpeed>
        <speed>4</speed>
        <term>10</term>
      </changeSpeed>
    </action>

Given this, both the direction and the speed of the bullet will start changing at the same time, with the direction change completing 10 frames after the speed change completes.

The exception is when there are `wait` tasks, `action`/`actionRef` tasks, or `repeat` tasks that have `wait` tasks nested within them. When execution reaches a `wait` task and the result is that waiting is necessary, no further tasks in the action are executed. Observe the previous definition with a `wait` task inserted:

    <action>
      <changeDirection>
        <direction>10</direction>
        <term>20</term>
      </changeDirection>
      <wait>10</wait>
      <changeSpeed>
        <speed>4</speed>
        <term>10</term>
      </changeSpeed>
    </action>

With this, the direction of the bullet begins to change while the speed remains the same. After 10 frames, the direction continues to change and the speed starts to change. After another 10 frames, both the direction and speed changes complete, at the same time.

**Attributes**

Name | Description | Required | Default
---|---|---|---
label | The name of this action. See [actionRef](#actionRef). | Only for top level nodes.| null

**Child elements**

Element | Description | Occurrences
---|---|---|---
[`accel`](#accel) | Changes the horizontal and vertical velocities of a bullet over a given number of frames. This is applied independently of its speed and direction. | Zero or more.
[`action`](#action) / [`actionRef`](#actionref) | `action`/`actionRef` nodes can be nested. This allows you to factor out common tasks or compose them. | Zero or more.
[`changeDirection`](#changedirection) | Changes the direction of a bullet over a given number of frames. | Zero or more.
[`changeSpeed`](#changespeed) | Changes the speed of a bullet over a given number of frames. | Zero or more.
[`fire`](#fire) / [`fireRef`](#fireref) | Fires a bullet. | Zero or more.
[`repeat`](#repeat) | Repeats a group of tasks a given number of times. | Zero or more.
[`vanish`](#vanish) | Causes this bullet to disappear. | Zero or more.
[`wait`](#wait) | Prevents execution of tasks after this one for a given number of frames. | Zero or more.

## `fire`

**Introduced:** 1.0

Fires a bullet in with a given direction and speed.

For both direction and speed, if it is defined, the value given in the `fire` node overrides whatever value is defined by the `bullet` node. If undefined, the value of the `bullet` node is used.

**Attributes:**

Name | Description | Required | Default
---|---|---|---
label | The name of this fire task. See [fireRef](#fireref). | Only for top level nodes. | null

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[direction](#direction) | Defines the direction to fire the bullet in. If undefined, the value defined by the `bullet` node is used. | At most one.
[speed](#speed) | Defines the speed to fire the bullet at. If undefined, the value defined by the `bullet` node is used. | At most one.
[bullet](#bullet) / [bulletRef](#bulletref) | Defines the bullet to fire. | Exactly one.

## `bullet`

**Introduced:** 1.0

Defines a bullet. A bullet can define a default direction and speed, which will be used when fired unless overridden by the `fire` node.

A bullet can define multiple actions. Each action is executed independently of all other actions. Consider this definition:

    <action label="spiral">
      <repeat>
        <times>10</times>
        <action>
          <fire>
            <direction type="sequence">18</direction>
            <bullet/>
          </fire>
          <wait>10</wait>
        </action>
      </repeat>
    </action>
    <bullet>
      <action>
        <actionRef label="spiral"/>
        <actionRef label="spiral"/>
      </action>
    </bullet>

Given this definition, because there is a `wait` node in the nested `action`, the two `spiral` actions are fired one after the other, completing after 200 frames (`10 times * 10 frames * 2 actions`). If, however, the actions are defined in the bullet node directly like this:

    <bullet>
      <actionRef label="spiral"/>
      <actionRef label="spiral"/>
    </bullet>

In this case, both actions are executed in parallel, firing the `spiral` bullets simultaneously, completing in 100 frames (`10 times * 10 frames`).

**Attributes:**

Name | Description | Required | Default
---|---|---|---
label | The name of this bullet. See [bulletRef](#bulletref). | Only for top level nodes. | null

**Child elements:**

Element | Description | Occurrences | Default
---|---|---|---
[direction](#direction) | Defines the direction to fire the bullet in. | At most one. | Aimed at the player location.
[speed](#speed) | Defines the speed to fire the bullet at. | At most one. | 1
[action](#action) / [actionRef](#actionref) | Defines the actions of this bullet. | Zero or more. | The empty action.

## `accel`

**Introduced:** 1.0

Changes the horizontal and vertical velocities of a bullet over a given number of frames. These are applied in addition to the speed and direction of the bullet.

Subsequent actions do not wait for this task to complete before executing. If you require that behaviour, you must add a `wait` node for the appropriate number of frames.

`term` is always rounded down to the nearest integer. If `term` is zero or negative, the bullet's horizontal and vertical velocities are immediately set to the target values.

**Child elements:**

Element | Description | Occurrences | Default
---|---|---|---
[horizontal](#speed) | Defines the target speed in the horizontal direction. | At most one. | No change is applied.
[vertical](#speed) | Defines the target speed in the vertical direction. | At most one. | No change is applied.
[term](#term) | Defines the number of frames over which to change to the target velocities. This value is rounded down to the nearest integer. | Exactly one. | Required.

## `actionRef`

**Introduced:** 1.0

References a labelled `action` node. This behaves exactly as if the `actionRef` node were directly replaced with the referenced `action` node.

[[Expressions|Expression]] within the referenced `action` that use variables `$1`, `$2`, etc. will have these values substituted by the results of evaluating the `param` child nodes.

Variables in expressions of the nested `action` that do not have a corresponding `param` node defined evaluate to `0`.

**Attributes:**

Name | Description | Required
---|---|---|---
label | The [action](#action) to reference. | Yes.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[param](#param) | Defines values for `$1`, `$2`, etc. for [[expressions|Expression]] within the referenced action. | Zero or more.

## `changeDirection`

**Introduced:** 1.0

Changes the direction of a bullet over a given number of frames.

Subsequent actions do not wait for this task to complete before executing. If you require that behaviour, you must add a `wait` node for the appropriate number of frames.

`term` is always rounded down to the nearest integer. If `term` is zero or negative, the bullet's direction is immediately set to the target value.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[direction](#direction) | Defines the target direction. | Exactly one.
[term](#term) | Defines the number of frames over which to change to the target direction. This value is rounded down to the nearest integer. | Exactly one.

## `changeSpeed`

**Introduced:** 1.0

Changes the speed of a bullet over a given number of frames.

Subsequent actions do not wait for this task to complete before executing. If you require that behaviour, you must add a `wait` node for the appropriate number of frames.

`term` is always rounded down to the nearest integer. If `term` is zero or negative, the bullet's speed is immediately set to the target value.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[speed](#speed) | Defines the target speed. | Exactly one.
[term](#term) | Defines the number of frames over which to change to the target speed. This value is rounded down to the nearest integer. | Exactly one.

## `fireRef`

**Introduced:** 1.0

References a labelled `fire` node. This behaves exactly as if the `fireRef` node were directly replaced with the referenced `fire` node.

[[Expressions|Expression]] within the referenced `fire` that use variables `$1`, `$2`, etc. will have these values substituted by the results of evaluating the `param` child nodes.

Variables in expressions of the nested `fire` that do not have a corresponding `param` node defined evaluate to `0`.

**Attributes:**

Name | Description | Required
---|---|---|---
label | The [fire](#fire) to reference. | Yes.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[param](#param) | Defines values for `$1`, `$2`, etc. for [[expressions|Expression]] within the referenced fire task. | Zero or more.

## `repeat`

**Introduced:** 1.0

Repeats an `action` a given number of times.

Repeated actions will prevent execution of further tasks if a `wait` node in the nested `action` node triggers.

`times` is always rounded down to the nearest integer. If `times` is zero or negative, the entire `repeat` node becomes a no-op.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[times](#times) | Defines the number of times to repeat the given action. This value is rounded down to the nearest integer.<br/><br/>This expression supports additional variables `$i`, the loop counter, and `$times`, the number of times to repeat. See [[Expression]] for more information. | Exactly one.
[action](#action) / [actionRef](#actionref) | Defines the action to repeat. | Exactly one.

## `vanish`

**Introduced:** 1.0

Causes the current bullet to disappear.

Tasks after a vanish node are not executed. For example, the following definition will not fire any bullets:

    <action>
      <vanish/>
      <fire><bullet/></fire>
    </action>

## `wait`

**Introduced:** 1.0

Wait for a given number of frames. Tasks defined after this task do not execute until the given number of frames have passed.

The number of frames to wait is always rounded down to the nearest integer. If it is zero or negative, the `wait` node is treated as a no-op.

**Child elements:**

Contents | Description
---|---
[[Expression]] | Defines the number of frames to wait. This value is rounded down to the nearest integer.

## `bulletRef`

**Introduced:** 1.0

References a labelled `bullet` node. This behaves exactly as if the `bulletRef` node were directly replaced with the referenced `bullet` node.

[[Expressions|Expression]] within the referenced `bullet` that use variables `$1`, `$2`, etc. will have these values substituted by the results of evaluating the `param` child nodes.

Variables in expressions of the nested `bullet` that do not have a corresponding `param` node defined evaluate to `0`.

**Attributes:**

Name | Description | Required
---|---|---|---
label | The [bullet](#bullet) to reference. | Yes.

**Child elements:**

Element | Description | Occurrences
---|---|---|---
[param](#param) | Defines values for `$1`, `$2`, etc. for [[expressions|Expression]] within the referenced action. | Zero or more.

## `direction`

**Introduced:** 1.0

Represents an angle, measured in degrees clockwise. The origin (i.e., the direction represented by the value 0) depends on the value of the `type` attribute.

**Attributes:**

Name | Description | Required | Default
---|---|---|---
type | Defines the origin. There are four valid values:<br/><br/>`aim`: the origin is the direction towards the player.<br/>`absolute`: the origin is directly upwards.<br/>`relative`: the origin is the direction of the current bullet.<br/>`sequence`: the origin is the direction of the most recently executed [fire](#fire) or [fireRef](#fireref). | No | `aim`

**Child elements:**

Contents | Description
---|---
[[Expression]] | Defines the number of degrees offset clockwise from the origin. A negative value represents an anti-clockwise offset. This value is not rounded.

## <a name="speed"></a>`speed` / `horizontal` / `vertical`

**Introduced:** 1.0

Represents a speed, measured in pixels per frame.

**Attributes:**

Name | Description | Required | Default
---|---|---|---
type | Defines what the given value is measured relative to. There are three valid values:<br/><br/>`absolute`: uses the given value directly without adjustment.<br/>`relative`: the given value is relative to the speed of the current bullet.<br/>`sequence`: for [changeSpeed](#changespeed) nodes, this value is added successively, such that the final speed is given by the formula `bullet.Speed + (term * value)`. Otherwise, it is relative to the speed of the most recently executed [fire](#fire) or [fireRef](#fireref). | No | `absolute`

**Child elements:**

Contents | Description
---|---
[[Expression]] | Defines the speed in pixels per frame. A negative value represents a bullet moving backwards. This value is not rounded.

## `term`

**Introduced:** 1.0

Represents a number of frames over which to interpolate some sort of change of state.

**Child elements:**

Contents | Description
---|---
[[Expression]] | Defines the number of frames. This value is rounded down to the nearest integer.

## `term`

**Introduced:** 1.0

Represents the number of times to [repeat](#repeat) an action.

**Child elements:**

Contents | Description
---|---
[[Expression]] | Defines the number of times. This value is rounded down to the nearest integer.

## `param`

**Introduced:** 1.0

Represents values to pass down into [actionRef](#actionref), [fireRef](#fireref), or [bulletRef](#bulletRef) nodes.

Within expressions in the referenced nodes, parameters can be referenced using `$1`, `$2`, and so on. Parameters are numbered in the order they are defined in the document, starting from 1. Variables that do not have a corresponding `param` node defined evaluate to `0`.

Parameters are evaluated once per frame, at the point in time when they are passed into the referenced nodes. For example, take this definition:

    <action label="top">
      <actionRef label="foo">
        <param>$rand</param>
      </actionRef>
    </action>
    <action label="foo">
      <repeat>
        <times>10</times>
        <action>
          <fire>
            <direction type="absolute">$1 * 360</direction>
            <bullet/>
          </fire>
        </action>
      </repeat>
    </action>

With this definition, when the "top" action is executed, all 10 bullets are fired in the exact same direction.

**Child elements:**

Contents | Description
---|---
[[Expression]] | Defines an arbitrary value to be passed into a referenced node. Values are not rounded.