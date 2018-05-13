## boxed-immutable

Immutable proxy wrapper with auto-vivification of intermediate objects/arrays with syntactic
sugar to keep access/modification to deeply nested properties looking almost the same as plain
object property access. Flexible data transforms to massage or validate the data on boxed state
creation or on property changes: [[Transforms]]

1. Create a boxed-immutable object proxy from any value, including `undefined` then access
   and/or modify its direct and nested properties, without concern to whether intermediate
   values are objects/arrays or whether they exist. The final result will either reflect the
   value of an actual property or be undefined if any intermediate properties were undefined or
   invalid.

2. Modify any direct or nested properties without affecting the original object/array. It will
   be shallow copied on first modification of any property. All further modifications will be
   done on the copy.

3. Get the full modified array/object or just the changed properties to pass to state updater
   such as [Redux] `dispatch()` or [React] component's `setState()`.

## Install

Use [npm](https://npmjs.com/) to install.

```sh
npm install boxed-immutable --save
```

## Usage

[![NPM](https://nodei.co/npm/boxed-immutable.png)](https://www.npmjs.com/package/boxed-immutable)

The concept behind this module is to create a protective box around a value: to box it.

For values inside the box, all properties return a proxy that does the job of keeping immutable
originals intact, track modified properties, auto-vivify containers when properties are set and
provide magic properties.

Any value can be boxed, traversed several levels deep into its property tree and at any point
take that property value out of the box. All access from this point on to the property and its
nested properties is on regular JavaScript object properties. If any intermediate property
access was invalid, the value of the unboxed property will be `undefined`.

Use the `_$` function to box any value. The function returns a proxy for the value it holds with
all the protection of never failing property access, never modifying the original value and
modification tracking. This is referred to as **boxed-in** proxy.

If the value held is an object or array you can partially take it out of the box by accessing
the **boxed-out** proxy with the `.$_` magic property of the **boxed-in** proxy. It will be of
the same type as the held value, provide immutability protection, modification tracking and
access to properties. Any property whose value is an array or object will also return a
**boxed-out** proxy for that property. Other property values will be return their plain
JavaScript values.

The **boxed-out** proxy has the advantage of having the original value type while providing
immutability and modification tracking when modified through property access (modification
through prototype functions is not yet implemented). It does not provide safe access to
non-existent deeply nested properties or intermediate container instantiation.

To get the value held in the box, regardless of its type, invoke the **boxed-in** proxy function
with no arguments, for example `_$(value).someField.anotherField.finalField()`.

The names used for **boxed-in** and **boxed-out** proxies can be changed by creating a box with
`createBox(options)`. The defaults visually signal that properties between `_$` and `.$_`
markers are boxed in, protected and not the plain JavaScript values they hold, while the
`_$.prop.intermediate.leaf()` naturally looks like the result should be the value of the final
property on the chain.

It is also advisable to adopt a variable naming convention to highlight when a variable holds a
boxed value of another variable by appending a `_$` suffix to the name. This convention conveys
that the properties you access through it are themselves **boxed-in**. Similarly, variables
holding **boxed-out** proxies should have a `$_` prefix on their name to convey their true
meaning.

Some code to show how it all comes together. Each example will be a continuation of the code in
the previous example, unless it starts with the `require('boxed-immutable')`

```javascript
const _$ = require('boxed-immutable').box;

let state = {
    isLoaded: false,
    isLoading: false,
    appSettings: {
        title: "The Title",
    }
};

let state_$ = _$(state);
let dashboardName = "overview";
let showDashboard;
let title;

showDashboard = state_$.appSettings.dashboards[dashboardName].showDashboard(); // result is undefined
title = state_$.appSettings.title(); // result is "The Title"
```

Modifying properties is even easier because they can be set without unboxing. It might seem
easier just to bang away on the unboxed state object but then you will not get immutability
barrier, same value optimization, `TypeError` and `ReferenceError` protection and parent
container instantiation. The following is a no-op:

```javascript
state_$.isLoaded = false;
```

On the other hand the next line will cause the proxy to make a shallow copy of the boxed value
and then set its `isLoading` property to `true`.

```javascript
state_$.isLoading = true; // this will shallow copy the underlying object and set its property
```

Now for some fun examples that would not work with JavaScript objects:

```javascript
state_$.appSettings.dashboards[dashboardName].showDashboard = true;
state_$.appSettings.dashboards[dashboardName].dashboardTitle = "Overview";

let newState = state_$;
```

At this point `newState` will be the same as if you did:

```javascript
let newState = {
    isLoaded: false,
    isLoading: true,
    appSettings: {
        title: "The Title",
        dashboards: {
            overview: {
                showDashboard: true,
                dashboardTitle: "Overview",
            },
        },
    },
};
```

If you want to only set defaults without overwriting existing values then it is easiest to use
the `.$_default` magic property. It is an l-value for assignment and a function for r-value
which you can use to pass complex initialization shapes. The l-value return result is dictated
by JavaScript and will be the value on the right of the `=` sign. The function return result
will be the boxed in proxy for `.default_$()` or the boxed out proxy for `.$_default()` to be
used for chaining or nested property access.

```javascript
state_$.appSettings.dashboards[dashboardName].showDashboard.$_default = false;
state_$.appSettings.dashboards[dashboardName].dashboardTitle.$_default = "Overview Dashboard";
state_$.appSettings.dashboards[dashboardName].isCollapsed.$_default = false;

let initState = state_$;
```

Above lines only modified `state_$` by adding a single property to the `overview` dashboard,
because the others were already not `undefined`:

```javascript
let initState = {
    isLoaded: false,
    isLoading: true,
    appSettings: {
        title: "The Title",
        dashboards: {
            overview: {
                showDashboard: true,
                dashboardTitle: "Overview",
                isCollapsed: false,
            },
        },
    },
};
```

Use the function versions for setting defaults on intermediate values and chain properties after
them. `$_default()` will only return a **boxed-out** proxy if the value is an object or array
while `default_$()` always returns a **boxed-in** proxy.

```javascript
state_$.appSettings.dashboards[dashboardName].$_default({
    showDashboard: false,
    dashboardTitle: "Overview Dashboard",
    isCollapsed: false,
});
```

The above is not equivalent to setting defaults on individual properties since it will only
affect the whole value, to get equivalent to setting individual properties specify `'merge'`
type default operation as the first argument. This will do a default merge for all properties
and their properties. If the value held is not undefined and not of the same type as provided
nothing will be done. See:
[`.$_default()` and `.default_$()` functions](#_default-and-default_-functions)

```javascript
state_$.appSettings.dashboards[dashboardName].$_default('merge', {
    showDashboard: false,
    dashboardTitle: "Overview Dashboard",
    isCollapsed: false,
});
```

To save the new state in full use `state_$.$_` or `state_$.$_modified` which will return the
modified value or `undefined` if no actual changes were made to the underlying state object.

If your update can handle a shallow delta, merging first level changed properties, use
`state_$.$_delta`, which only returns full first level properties that were changed.

`state_$.$_deepDelta` will return only changed properties for all values regardless how deep.
Use this if merging changed values makes sense or if you need a minimal delta for other
purposes.

### Auto-Vivication of intermediate properties

When setting properties on non-existent or non-object properties the proxy will auto-create the
array or object, ie. auto-vivify it.

Auto-vivication takes the property name into account: integers >= 0, whether numbers or numbers
in strings will create an `Array`, everything else will create an `Object`.

You can use the special `end of array` value of `"_$"` or just the global box `_$` or `._$` of
any boxed property when setting an array property to have the value added to the end of the
array. Effectively, `_$` is always equal to the length of the array.

```javascript
let empty = _$();

// all are equivalent for arrays it is equivalent to push. 
empty["_$"] = 5;
empty[_$] = 5;
empty._$ = 5;  // simplest alternative
// result: [5]

empty._$ = 10;
// result: [5, 10]

empty._$ = 20;
let result = empty.$_;
// result: [5, 10, 20]
```

For symmetry, you can also use the end of array index (`_$` or `''`) on objects. In case of
objects `_$` is equal to the greatest integer key which is >= 0 in the object or 0 if no integer
keys exist. The goal is to make boxed values allow setting properties like their unboxed
JavaScript counterparts.

It is equivalent to copying object properties to an array, doing a push on that array and
copying the resulting properties back. This is not how it is implemented but conceptually it is
the same.

The following will create an object:

```javascript
let empty = _$();

empty.field = 5; // result: {field: 5}
empty._$ = 10; // result: {0: 10, field: 5}
empty._$ = 20; // result: {0: 10, 1: 20, field: 5}
empty._$ = 20; // result: {0: 10, 1: 20, field: 5}

let result = empty.$_; // result: {0: 10, 1: 20, field: 5}
```

```javascript

let obj = {};

obj.prop = "a";
obj[0] = 5;
obj[1] = 15;
obj[2] = 25;
// result: {0: 5, 1:15, 2:25, prop: "a"}

// the same can be achieved with, without having to increment the index
let obj = _$({});

obj.prop = "a";
obj._$ = 5;
obj._$ = 15;
obj._$ = 25;
let result = obj.$_;
// result: {0: 5, 1:15, 2:25, prop: "a"}
```

:warning: When a value is set on the parent collection it orphans the boxed properties of the
parent. These detached properties will still work but only on their own copy of the data since
they are now detached from the root. If you hold on to a reference to a property obtained before
the parent value was set, then you will hold an orphaned boxed value.

It will happen when you do something like:

```javascript
let boxed_$ = _$();

let nested_$ = boxed_$.level1.level2.level3;
nested_$._$ = 0;
nested_$._$ = 1;
nested_$._$ = 2;
// boxed is now: { level1: { level2: { level3: [0,1,2]}}};

boxed_$.level1.level2.level3 = [0,1,2,3]; // this will detach all boxed properties from level3 and deeper, including the nested refernced  

nested_$._$ = 3;
nested_$._$ = 4;
nested_$._$ = 5;
// nested is [0,1,2,3,4,5]
// boxed_$ is still: { level1: { level2: { level3: [0,1,2,3]}}};
```

### Options

You can change options for how the boxing handles setting properties whose value is `undefined`
and modify the suffix/prefix used for boxed in/boxed out proxies and magic properties:

Use the `createBox(options)` function from the module to create a boxing function with
non-default options:

```javascript
const createBox = require('boxed-immutable').createBox;
const __$ = createBox({boxedOutPrefix: "$__", boxedInSuffix:"__$"});

// Now all your properties are wrapped and magic properties end with two $ 
let obj = __$();

obj.field.subField = 4;
obj.prop.__$ = "a";
obj.prop.__$ = "b";
obj.prop.__$ = "c";

let result = obj.$_value_;
// result: { field: { subField: 4 }, prop: [ "a", "b", "c"] };
```

| Option                             | Default                             | Description                                                                                                                                                   |
|:-----------------------------------|:------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `deleteEmptyCollections`:          | `true`                              | if deleting a property results in an empty collection, delete that too                                                                                        |
| `ignoreUndefinedProperties`:       | `true`                              | when copying delta and deepDelta ignore properties with `undefined` value                                                                                     |
| `arrayDeltaObjects`:               | `false`                             | return array delta as objects with index as key                                                                                                               |
| `arrayDeltaObjectMarker`:          | `undefined`                         | field name to set when returning array delta as objects, `undefined` means don't set                                                                          |
| `arrayDeltaObjectMarkerValue`:     | `undefined`                         | value for above                                                                                                                                               |
| `arrayDeltaPartials`:              | `false`                             | return array delta as partials, any unset indices will be `undefined`                                                                                         |
| `arrayDeepDeltaObjects`:           | `false`                             | return array deepDelta as objects with index as key                                                                                                           |
| `arrayDeepDeltaObjectMarker`:      | `undefined`                         | field name to set when returning array deepDelta as objects, `undefined` means don't set                                                                      |
| `arrayDeepDeltaObjectMarkerValue`: | `undefined`                         | value for above                                                                                                                                               |
| `arrayDeepDeltaPartials`:          | `true`                              | return array deepDelta as partials, any unset indices will be `undefined`, false will return array delta from index 0 to last modified index                  |
| `boxedOutPrefix`:                  | `"$_"`                              | take value outside the box, also changes the suffix                                                                                                           |
| `boxedInSuffix`:                   | `"_$"`                              | keep value inside the box                                                                                                                                     |
| `setTransforms`:                   | `undefined`                         | transforms to apply to object state on modification                                                                                                           |
| `getTransforms`:                   | `undefined`                         | transforms to apply to object state at load time                                                                                                              |
| `canBox`: *                        | `(value, prop, collection) => true` | function whose return value tests true if value can be boxed, otherwise it is used as is, becomes a reference. It is not change tracked or mutation protected |


\* `canBox(value, prop, collection)` function gets: `value` value of the property, `prop` the
property name and the `collection` the value (not boxed proxy) of the collection holding the
property as its arguments and returns whether or not this property value can be wrapped in a
boxed proxy. If a value is not wrapped it will be used as is and not have immutability
protection, change tracking or `TypeError` protection. The advantage is that it can then be used
by reference and multiple copies will not be created of its properties.


## API

### `require('boxed-immutable').box`

This is a function which will wrap the argument passed to it in a boxed proxy.
`require('boxed-immutable')._$` is a synonym. The proxy makes wrapped and magic properties
available on the boxed value. To customize options use
`require('boxed-immutable').createBox(options)` function to create your `box` function. The
default box is not special, it is created using `createBox(defaultOptions)`.

Magic properties' suffix will reflect the setting of boxed in and boxed out proxy names
specified in the options for the `createBox()` function.

Properties can potentially have separate `get`, `set`, `delete` and `call` behaviors as
exhibited by the `._$` property, `.$_default` and others.

| Property       | Get                                                                                           | Set                                                                              | Delete                    | Call                                                                                                                                                                            |
|:---------------|:----------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------|:--------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `_$`           | **boxed-in** proxy for the boxed object                                                       | append end of array/object (using integer properties)                            | error                     | **boxed-in** proxy [`.$()` function](#_-function)                                                                                                                               |
| `$_`           | **boxed-out** proxy, if value is an array/object otherwise value                              | set value of boxed property and mark as modified                                 | delete property in parent | error                                                                                                                                                                           |
| `$_forEachKey` | function                                                                                      | error                                                                            | error                     | functions executes callback for each property key `.$_forEachKey((prop, boxedOutProxy, unboxedValue) =>{});` skips `undefined` values, for arrays prop is an integer >=0        |
| `forEachKey_$` | function                                                                                      | error                                                                            | error                     | functions executes callback for each property key `.forEachKey_$((prop, boxedInProxy, unboxedValue) =>{});` skips `undefined` values, for arrays prop is an integer >=0         |
| `$_if`         | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is not falsey passing **boxed-out** proxy value if possible, returns result of call or undefined if not called                                 |
| `$_ifDefined`  | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is not `undefined` passing **boxed-out** proxy value if possible, returns result of call or undefined if not called                            |
| `$_ifValid`    | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is not `undefined` or `null` passing **boxed-out** proxy value if possible, returns result of call or undefined if not called                  |
| `$_ifArray`    | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is an array passing **boxed-out** proxy value if possible, returns result of call or undefined if not called                                   |
| `$_ifObject`   | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is an object passing **boxed-out** proxy value if possible, returns result of call or undefined if not called                                  |
| `if_$`         | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is not falsey passing **boxed-in** proxy value if possible, returns result of call or undefined if not called                                  |
| `ifDefined_$`  | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is not `undefined` passing **boxed-in** proxy value if possible, returns result of call or undefined if not called                             |
| `ifValid_$`    | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is not `undefined` or `null` passing **boxed-in** proxy value if possible, returns result of call or undefined if not called                   |
| `ifArray_$`    | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is an array passing **boxed-in** proxy value if possible, returns result of call or undefined if not called                                    |
| `ifObject_$`   | function                                                                                      | error                                                                            | error                     | executes callback if boxed value is an object passing **boxed-in** proxy value if possible, returns result of call or undefined if not called                                   |
| `path_$`       | function                                                                                      | error                                                                            | error                     | retrieves nested property given by `string` path argument, returns **boxed-in** proxy of final property                                                                         |
| `$_path`       | function                                                                                      | error                                                                            | error                     | retrieves nested property given by `string` path argument, returns value of final property, this is an optimized version of doing `.path_$(path)()` or `.path_$(path).$_value`. |
| `$_value`      | value held in the box, modified or original                                                   | set value in the box and set modified if different                               | same as above             | error                                                                                                                                                                           |
| `$_modified`   | value if modified else undefined                                                              | same as above                                                                    | same as above             | error                                                                                                                                                                           |
| `$_default`    | function                                                                                      | set value if it is undefined, otherwise do nothing                               | delete value in parent    | `.$_default(arg)` if the value held in the box is undefined set it to `arg` and return boxed out value (proxy for array/object or value held                                    |
| `default_$`    | function                                                                                      | set value if it is undefined, otherwise do nothing                               | delete value in parent    | `.default_$(arg)` if the value held in the box is undefined set it to `arg` and return boxed in proxy for chaining                                                              |
| `$_delta`      | modified properties of first level, full props thereafter: shallow delta                      | shallow delta update of properties, set all properties to properties in value    | error                     | error                                                                                                                                                                           |
| `$_deepDelta`  | modified properties from nesting all levels: deep delta                                       | deep delta update, only properties provided in value of all levels are changed.  | error                     | error                                                                                                                                                                           |
| `$_array`      | return boxed out proxy of an array. Valid non-arrays will be wrapped in [], invalid return [] | error                                                                            | error                     | error                                                                                                                                                                           |
| `$_object`     | return boxed out proxy of an object. Arrays converted to objects, non-objects return {}       | error delta update, only properties provided in value of all levels are changed. | error                     | error                                                                                                                                                                           |

#### `._$()` function

The `_$` magic property returns the **boxed-in** proxy, so `boxedValue_$._$(params)` is the same
as `boxedValue_$(params)`. The `._$` **boxed-in** proxy property is available on all
**boxed-in** and **boxed-out** proxies.

* no arguments, or `undefined`: returns the value held in the box

* any other than function: set the value held in the box and returns boxed in proxy for
  chaining.

* function: passes the boxed in proxy to the function, returns result of the function call.

  ```javascript
  let state_$ = _$(state);
  
  state_$.appState.dashboards.userData(_$ => {
      // _$ here is equivalent to state_$.dashboards.userData 
      if (condition) {
          // fill with values
          _$.undoList.items(_$ => {
              // here _$ is equivalent to state_$.dashboards.userData.undoList.items
          });
      }
  });
  
  ```

#### `.$_default()` and `.default_$()` functions

These will set their boxed value if it is `undefined`. Optionally the object's nested structure
will be initialized if `levels` option is provided.

* `.$_default()` returns a **boxed-out** value, a proxy or held value if it is not array or
  object
* `.default_$()` returns a **boxed-in** proxy for chaining

Function arguments:

* `(value)`: value will be used to set the boxed value if it is `undefined`
* `(levels, value)`: value will be used to set the boxed value if it is `undefined`, otherwise
  if the value is an object and its type is the same as the contained value then will set
  defaults `levels` deep of nested children.

  `levels` argument can be one of the following:

  * integer or integer string value : number of levels given
  * 'deep': all levels
  * 'merge': all levels
  * 'shallow': 1 level deep
  * Object then its contained `levels` property will be used to set the levels for updating
    defaults.

Using the `.default` magic properties you can include your initialization values in the middle
of accessing properties:

```javascript
let isShown = state_$.appSettings.dashboards[dasboardName].default_$(1, {
    showDashboard: true,
    collased: false,
}).showDashboard();
```

#### `.$_if` and `.if_$` functions

All the `if` functions take a callback function taking single argument. They all apply their
pre-condition and if met will call the callback and return the result of the call. If no call is
made they will return `undefined`.

Pre-conditions:
* `if` : boxed value is considered `true` by JavaScript
* `ifDefined` : boxed value is not `undefined`
* `ifValid` : boxed value is not `undefined`, `null` or `NaN`
* `ifObject` : boxed value is an `Object` or `Array`
* `ifArray` : boxed value is an `Array`

Because a property value may be deeply nested, it is a typing pain to have to test it for being
valid first, then perform some operation on it.

For example, if you expect an array value and need to `.join()` its content, you will need to
unbox the value, test it for being a valid array then apply the join. It is much easier to
write:

```javascript
let text = boxed_$.some.property.path.toArray.$_ifArray(arr=>arr.join(','));
```

The result will be the joined value or `undefined` if there is no such property on the selected
path.

Passing more than one argument to the `if` functions will instead invoke the function with
`this` set to the value:

```javascript
callback.apply(value, Array.prototype.slice.call(arguments,1));
```

This allows to pass a prototype function for held values without bothering to be the middleman.
If no arguments need to be passed, you will need to add a dummy `undefined` just to let `if`
functions know that an alternate calling form should be used.

The join example could be re-written as:

```javascript
let text = boxed_$.some.property.path.toArray.$_ifArray(Array.prototype.join, ',');
```

### `require('boxed-immutable').boxState` function

Provides a boxed proxy to immutable state, with `.save()` and `.cancel()` methods for saving or
canceling state changes. With minimal code this allows transparent access to current state
without the callers worrying about stale data or how to apply the changes back to the state
holder.

Applying partial changes to component's state is as easy as setting a value in a `boxState`
instance and invoking `.save()`

```javascript
const boxState = require('boxed-immutable').boxState;

// your function for returning the current immutable state object
function getSimpleState() {
}

let state_$;

// your current function for setting a new state 
function saveState(newState) {
    // 1. update state
    // 2. regardless of how this function is called, cancel 
    //    the cached boxed state, then next access will be forced to 
    //    get a fresh state
    state_$.cancel();
}

// wrap in proxy so boxed state can be provided automatically
// use in new getState to get boxed state using default createBox options
state_$ = boxState(() => {
    return getSimpleState();
}, (modified, boxed) => {
    // call the save state function to apply changes in full
    saveState(modified);

    // or if your saveState can handle delta
    //saveState(boxed.$_delta$);
    // or anything else without having to change the users of your state API
});

// use new function to provide access to now boxed immutable state
function getState() {
    return state_$;
}

function handleEvent() {
    // somewhere in the code.
    let state_$ = getState();

    // can use state as before or as boxed state, except now there is no need to get a new state 
    // every time. The same state will reflect latest changes. Make a copy if you need immutable state

    // NOTE: properties returned by state_$ are mutable, make a copy of state_$.$_value 
    // or use the old getSimpleState() function if you need an immutable copy between state change  
    
    // make changes to state_$ properties

    // saving is handled by the provider instead of having the caller know how to update state
    state_$.save(); // save changes
    // state_$.cancel(); // or to discard changes
    // next access to any property of the boxed state will get a fresh copy of the state
}
```

| Property | Get      | Set   | Delete | Call                                                                                                                                |
|:---------|:---------|:------|:-------|:------------------------------------------------------------------------------------------------------------------------------------|
| `save`   | function | error | error  | calls the saveState callback passed to `boxState` function, callback only called if there were changes made to boxed object         |
| `cancel` | function | error | error  | cancels any changes, next access will get new current state, returns `undefined` or delta which can be used to re-apply the changes |

#### boxState(getState, saveState, options)

```javascript
const boxState = require('boxed-immutable').boxState;
const boxedState = boxState();
```

Used to construct a new boxed state proxy.

| argument    | default | Description                                                                                                                              |
|:------------|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------|
| `getState`  | none    | callback to obtain the current state                                                                                                     |
| `saveState` | none    | callback to save modified, arguments: (newState, boxedState), return value passed back to caller of `save()`.                            |
| `options`   | box     | options to use. Can be a box as provided by boxedImmutable.box or boxedImmutable.createBox(), then all other options are set to defaults |

`options`:

| Option             | Default      | Description                                                                                                                                      |
|:-------------------|:-------------|:-------------------------------------------------------------------------------------------------------------------------------------------------|
| `box`:             | global `box` | Which box creation to use for each new boxed state object                                                                                        |
| `saveBoxedProp`:   | `'save'`     | name of the `save` property to use, allows changing of the function to 'commit' or something that will not conflict with your state's properties |
| `cancelBoxedProp`: | `'cancel'`   | name of the `cancel` property to use, allows changing of the function to something that will not conflict with your state's properties           |
| `getTransforms`    | `undefined`  | get-transforms to use when creating a boxed state                                                                                                |
| `setTransforms`    | `undefined`  | set-transforms to use when creating a boxed state                                                                                                |

#### boxOut(array|object)

```javascript
const boxOut = require('boxed-out').boxOut;
const boxedOut = boxOut(arg);
```

Used to construct a boxed-out object or array that has the extra prototype functions these get
when accessed through a boxed-proxy. Does not provide immutability or modification tracking,
only prototype convenience functions. This adds ability to use the same functions on regular
objects and arrays. It also enables using filter, map, reduce, etc to be used on Object
properties and on Array properties, not just integer indexed properties.

| argument | default | Description                                                                           |
|:---------|:--------|:--------------------------------------------------------------------------------------|
| arg      | none    | object or array to enhance with **boxed-out** proxy methods (not magical method `_$`) |

Functions available on boxed-out argument:

| Method             | Object Arg                     | Array Arg                     | Description                                                                                                                                                     |
|:-------------------|:-------------------------------|:------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `filteredProps`    | yes                            | yes                           | property extraction to new object/array using filter value, array, object or function, this is copyFiltered applied to a new instance with `this` as the source |
| `filterProps`      | yes                            | yes                           | `.filter` equivalent for objects, takes same argument: callback(value,key,object) and thisArg                                                                   |
| `mappedProps`      | yes                            | yes                           | object property value mapping, similar to `map` for arrays except builds object with original property name and mapped value                                    |
| `mapProps`         | yes                            | yes                           | builds an array of values returned from callback applied to array/object properties, order of property iteration given by `each`                                |
| `copyFiltered`     | yes                            | yes                           | copying of selected properties, filter provides inclusion predicate                                                                                             |
| `copyFilteredNot`  | yes                            | yes                           | copying of not selected properties. ie. filter provides exclusion predicate                                                                                     |
| `eachProp`         | yes                            | yes                           | `forEach` like for object and array properties. Order of property iteration not guaranteed.                                                                     |
| `each`             | yes                            | yes                           | `forEach` like for objects with Array index type properties iterated first (in increasing order) then non-indexed properties sorted by `sort()`                 |
| `eachRight`          | yes                            | yes                           | `each` but properties iterated in reverse order                                                                                                                 |
| `cloneArrayObject` | yes                            | yes                           | shallow copy array/object, but array's non-indexed properties are also copied                                                                                   |
| `deleteItems`      | no                             | yes                           | delete array simple (not object or array, etc) items by value, given in array or object properties                                                              |
| `arrayLength`      | yes                            | yes                           | equivalent to array `length` property for objects. Will find the maximum array index property of an object, for arrays it is just `length`                      |
| `deepClone`        | yes                            | yes                           | deepClone array/object, with argument for number of levels                                                                                                      |
| `mergeDefaults`    | yes                            | yes                           | mergeDefaults, with options for levels, whether current object is immutable and whether to deepClone source when copying its values                             |
| `someProps`        | yes                            | yes                           | `some` equivalent for object properties                                                                                                                         |
| `everyProp`        | yes                            | yes                           | `every` equivalent for object properties                                                                                                                        |
| `reduceProps`      | yes                            | yes                           | `reduce` equivalent for object properties, order of iteration not guaranteed, same as `eachProp`                                                                |
| `reducePropsLeft`  | yes                            | yes                           | `reduce` equivalent with order given by `each`                                                                                                                  |
| `reducePropsRight` | yes                            | yes                           | `reduceRight` equivalent for object properties                                                                                                                  |
| `hasOwnProperties` | yes                            | yes                           | returns `true` if object array has own properties, optionally takes an argument for properties to be ignored                                                    |
| `filter`           | synonym for `filterProps`      | `Array.prototype.filter`      | corresponding method for object properties                                                                                                                      |
| `map`              | synonym for `mapProps`         | `Array.prototype.map`         | corresponding method for object properties                                                                                                                      |
| `forEach`          | synonym for `each`             | `Array.prototype.forEach`     | corresponding method for object properties                                                                                                                      |
| `some`             | synonym for `someProps`        | `Array.prototype.some`        | corresponding method for object properties                                                                                                                      |
| `every`            | synonym for `everyProp`        | `Array.prototype.every`       | corresponding method for object properties                                                                                                                      |
| `reduce`           | synonym for `reducePropsLeft`  | `Array.prototype.reduce`      | corresponding method for object properties                                                                                                                      |
| `reduceRight`      | synonym for `reducePropsRight` | `Array.prototype.reduceRight` | corresponding method for object properties                                                                                                                      |


### Iteration over properties

The iteration functions all implement a mechanism for the `callback` function to break out of
the loop similar to how it can be done in a regular loop. Lambda iteration is a `PITA` for some
applications without the ability to cut the iteration short.

To break out of an iteration the callback can return `BREAK` a value defined in the
`boxedImmutable.util` library. `eachProp`, `each` and `eachRight` also have a mechanism to return
a value which the callback can set by returning `BREAK(arg)`. With these two mechanisms it is
possible to break out of an iteration and have these iterators return a value the same way it
can be done in regular looping constructs.

To prepare a default return value before invoking a callback which can potentially use the
simple `BREAK` return value, you can use `BREAK.setDefault(arg)`, returning `BREAK` will then be
equivalent to returning `BREAK(arg)`.

Some iterators define the default value that will be returned if a callback `BREAKs` our of a
loop or ignore the value returned through BREAK where their return value is determined by their
operation.

[React]: https://reactjs.org
[Redux]: https://redux.js.org

