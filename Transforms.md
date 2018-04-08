Transforms get to change the value which is stored in the boxed property when the property is
changed.

Transforms can be associated with a property or applied to all properties of the container by
setting their associated property name to an empty string `''`, which for a boxed property also
means the end of the array.

Transform configuration can only be set on the box creation function and is attached to the root
of every box that this function will create. Based on the properties defined in the transforms
object the root will pass relevant transforms to the property proxies it instantiates.

The original desire for having ability to transform data was getting tired of forgetting to turn
React component properties into booleans and getting exceptions. The best solution I saw was to
configure the boxed state component so that every other part of the code can forget about
turning values into booleans.

It seemed likely, a general solution could come in handy so this implementation was born.

Transforms are defined with the same shape as the root state object:

An example of a transform to set flags to true/false booleans when they are set:

```javascript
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

// for illustration purposes
let stateShape = {
    dashboards: {
        overview: {},
        mismatches: {},
        translation: {},
    },
};

const stateTransforms = {
    dashboards: {
        '': dashBoardTransforms, // this will match any property key, ie. all dashboards
    },
};

// create boxed state using this box
const transformingBox = boxedImmutable.createBox({ transforms: stateTransforms });

// our current immutable state
let state = {
    // dashboards: {
    //     overview: {},
    //     mismatches: {},
    //     translation: {},
    // },
};

// Now setting dashboard properties with transforms will always result in the values being true or false
const state_$ = boxedImmutable.boxState(() => {
    return state;
}, (modified, boxed) => {
    state_$.cancel();
    state = modified;
}, transformingBox);

state_$.dashboards.overview.showDashboard = undefined;
let showDashboard = state_$.dashboards.overview.showDashboard();
```

:warning: The above transform will prevent the boolean properties from being deleted, because
that would make them `undefined` and the transform ensures that they are always `true` or
`false`.

A transform function is has the following form:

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
of all numbers in a container, with integer keyed properties >= 0. It will work on Arrays and Objects. The
total sum is stored in the container's `total` property. As values are added, changed or deleted
at the end of the sequence, the `total` property is adjusted.

It needs to be applied with an empty property value so it matches all properties of the
container. Like this: 

```javascript
const transforms = {
    withTotals: {
        '': totalTransform,
    },
};
```

For a state property either an array or an object:

```javascript
let state = {
    withTotals: [],
};
```

It was only implemented to test the transforms API. It not intended or recommended to be used in
real applications:

```javascript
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
