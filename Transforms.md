The original desire for having ability to transform state was forgetting to turn React component
properties into booleans and getting exceptions. The best solution seemed to be able to
configure the boxed state component for doing this conversion so that every other part of the
code can forget about turning values into booleans.

It seemed likely, a general solution could come in handy so this implementation was born.

## Overview

Transforms are functions assigned to the shape of the data of an object that modify its state.
Transforms come in two varieties: get-transforms and set-transforms. Other than when they are
invoked there is no difference between functions used to implement them and the same functions
can be used for both transforms.

Under the hood, the boxed proxy invokes the same method in the constructor that set value method
invokes when the boxed value is set via `boxedValue_$._$ = value` or `boxedValue_$(value)`. The
only difference is one uses get-transforms configuration and the other set-transforms.

Having both get and set transforms configured identically will transform initial values and all
changed values, ensuring that regardless of when a property got its value, the transform will be
applied.

Transforms can be associated with a property or applied to all properties of the container by
setting their associated property name to the boxed-in property name string `'_$'`, which for a boxed
property also means the end of the array and for transforms means apply to all properties.

The transform can use the property argument it is passed to filter or modify its behaviour based
on the property name. Since the transform is simple and quick to write, for small property lists
it may be simpler to assign it to all properties and have it filter properties by name and only
apply the transform to applicable properties than to have to configure the transforms for each
property individually.

Transforms are applied to one property at a time with transforms assigned to specific property
are applied before transforms for all properties of the container. The value returned by a
transform is passed as the value to the next transform. The old property argument contains the
property value before any transforms are applied for all transforms. 

Here is an example of a transform which sets all properties of its container whose name ends in
`Flag` to boolean values, assigns this transform to all properties of the root container:

```javascript
const _$ = require('boxed-immutable').box;

function endsWith(arg, suffix) {
    return arg.substr(arg.length - suffix.length) === suffix;
}

function flagsToBoolean(value, prop, oldValue, getProp, setProp) {
    if (prop !== 'Flag' && endsWith(prop, 'Flag')) {
        return !!value;
    }
    return value;
}

let state = {
    numFlag: 0,
    nullFlag: null,
    stringFlag: 'yes',
    arrFlag: [],
    objFlag: {},
};

const allFlagsToBoolean = {
    '_$': flagsToBoolean,
};

const transforms = {
    getTransforms: allFlagsToBoolean,  // only applied when boxed proxy is created
    setTransforms: allFlagsToBoolean,  // only applied when values are set or deleted
};

const boxedState_$ = _$.withBoxOptions(transforms, state);

// getting the value of the boxedState_$. will yield:
let reportedState = {
    numFlag: false,
    nullFlag: false,
    stringFlag: true,
    arrFlag: true,
    objFlag: true,
};
//expect(boxedState_$.$_value).toEqual(reportedState);

// setting any flag, including a new one will apply the transform because we have also provided a setTransform 
boxedState_$.newFlag = 5;

let flag = boxedState_$.newFlag();  // flag will equal true
//expect(flag).toBe(true);
```

Property transforms can be:
* functions which perform the transform, 
* objects which define transforms for the object's properties or 
* arrays which can contain both. The transforms in an array will be applied in order of their
  appearance, with the result of one transform being passed as the value to the next.

Transform configuration can be set on the root box creation function, in which case it will be
attached to the root of every box that this function will create by providing options with
transforms to `require('boxed-immutable').createBox()` or by overriding default box option on
any box function with its `withBoxOptions` property `_$.withBoxOptions(options, ...)`.

:warning: `withBoxOptions` will override only root box instance options such as `getTransforms`
and `setTransforms` for custom box context options you still need to crate a box function using
the `createBox(options)` function from the `boxed-immutable` module.

:warning: Transformations will not create missing properties that would have their `undefined`
value changed to something else. Only existing properties with a value other than `undefined`
have transformations applied on their value. Creation of missing or undefined properties is
performed by the `.$_default` and `.default_$` properties.

## Get-Transforms

Get-Transforms are run against the root boxed value and get to adjust what is initially loaded
into the boxed state. If the loaded state is affected by the transforms then it will be marked
as modified. The advantage of get transforms is that they are run once at creation and
thereafter the state is accessed unhindered by transforms. The disadvantage is that
modifications to the object properties will not be updated unless the new state is committed and
the boxed object recreated with the new state.

For React and Redux based states this is not an issue since modifications are not visible to the
rest of the code until they are applied and reloaded. 

Get-Transforms also have the advantage that they can access and modify any value in the boxed
root and are not limited to dealing only with their immediate container because there is no
property change propagation to nested properties. Everything happens at boxed root creation
time.

Since get and set transforms are identical, details are covered in the set-transforms section.

## Set-Transforms

Set-transforms get to change the value of the property when the property is changed but before
it is applied.

Transforms are defined with the same shape as the root state object:

An example of a transform to set flags to true/false booleans when they are changed:

```javascript
const boxedImmutable = require('boxed-immutable');

let dashBoardState = {
    showDashboard: false,
    collapsed: false,
    dashboardTitle: "",
};

function toBoolean(value) {
    return !!value;
}

const dashBoardTransforms = {
    showDashboard: toBoolean,
    collapsed: toBoolean,
};

let stateShape = {
    dashboards: {
        overview: {},
        mismatches: {},
        translation: {},
    },
};

const stateTransforms = {
    dashboards: {
        '_$': dashBoardTransforms, // this will match any property key, ie. all dashboards
    },
};

const transformingBox = boxedImmutable.createBox({ setTransforms: stateTransforms });

// create boxed state using this box
let state = {
    // dashboards: {
    //     overview: {},
    //     mismatches: {},
    //     translation: {},
    // },
}; 

// our current immutable state
const state_$ = boxedImmutable.boxState(() => {
    return state;
}, (modified, boxed) => {
    state_$.cancel();
    state = modified;
}, transformingBox);

state_$.dashboards.overview.showDashboard = undefined;
let showDashboard = state_$.dashboards.overview.showDashboard();
//expect(showDashboard).toBe(false);
```

:warning: The above transform will prevent the boolean properties from being deleted, because
that would make them `undefined` and the transform ensures that they are always `true` or
`false`. To allow deletions the transform function needs to allow `undefined` value.

### Transform function

```javascript
/**
 * Called from withing a boxed proxy when a property is set or deleted
 * 
 * Ability to get/set properties are limited to the same container.
 * 
 * Get and Set functions should only be used if the transform needs to store/change other properties based on 
 * the change to this property. No additional transforms will be invoked on these properties.
 * 
 * They are considered house-keeping and the transform should set them in their desired value.
 * 
 * These properties are not written to the container until all transforms are complete. 
 * The changes are then written out in bulk. In spite of this after a set
 * 
 * @param value new property value, may reflect changes made by other transforms
 * @param key   property key
 * @param oldValue original value, before any transforms were applied 
 * @param getValue get property value function from the same container as the property., takes key and returns value
 * @param setValue set property set property value function from the same container, takes key and value
 * @return  changed or unchaned value
 * 
 * 
 */
function transform(value, key, oldValue, getValue, setValue) {

    
}
```

An example of a ridiculous implementation of a transform which automatically calculates the sum
of all numbers in a container for integer keyed properties >= 0. It will work on Arrays and
Objects. The total sum is stored in the container's `total` property. As values are added,
changed or deleted, the `total` property is adjusted.

It was only implemented to test the transforms API. It not intended or recommended to be used in
real applications:

It needs to be applied with an empty property value so it matches all properties of the
container. 

```javascript
let state = {
    withTotals: [],
};

const transforms = {
    withTotals: {
        '_$': totalTransform,   // applied to all properties of the container
    },
};

function toArrayIndex(arg) {
    const n = Number.parseFloat(arg);
    return Number.isInteger(n) && +n === n && n >= 0 ? n : undefined;
}

function toNumberOrUndefined(arg) {
    const n = Number.parseFloat(arg);
    // noinspection EqualityComparisonWithCoercionJS
    return n == arg ? n : undefined;
}

function totalTransform(value, prop, oldValue, getProp, setProp) {
    // total all the values
    prop = toArrayIndex(prop);
    if (prop !== undefined) {
        const oldTotal = toNumberOrUndefined(getProp('total'));
        const oldIndices = getProp('totaled');
        const indices = oldIndices || [];

        let total = oldTotal || 0;

        let indexOf = -1;
        if (oldTotal !== undefined) {
            indexOf = indices.indexOf(prop);
            if (indexOf !== -1) {
                oldValue = toNumberOrUndefined(oldValue);
                if (oldValue !== undefined) {
                    total -= oldValue;
                }
            }
        }

        const newValue = toNumberOrUndefined(value);
        if (newValue !== undefined) {
            total += newValue;
            if (indexOf === -1) indices.push(prop);
        }

        if (oldTotal !== total) {
            setProp('total', total);
        }
        if (indices !== oldIndices) {
            setProp('totaled', indices);
        }
    }
    return value;
}
```
