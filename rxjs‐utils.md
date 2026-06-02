## Introduction

`@ibenvandeveire/rxjs-utils` aims to support RXJS developers by introducing a series of easy to use operators and types.

## Installation

Install the package first:

```shell
npm install @ibenvandeveire/rxjs-utils
```

## Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Introduces new features and breaking changes
- `minor`: Introduces new features and non breaking changes
- `patch`: Fixes bugs and other issues

## Contents

### Types

A collection of interfaces that extend the default Observable.

#### ObservableBoolean

```typescript
type ObservableBoolean = Observable<boolean>;
```

#### ObservableArray

```typescript
type ObservableArray<T> = Observable<T[]>;
```

#### ObservableString

```typescript
type ObservableString = Observable<string>;
```

#### ObservableNumber

```typescript
type ObservableNumber = Observable<number>;
```

#### ObservableRecord

```typescript
type ObservableRecord<DataType, DataId extends string | symbol | number = string> = Observable<
	Record<DataId, DataType>
>;
```

#### ObservableBooleanRecord

```typescript
type BooleanRecord = Record<string, boolean>;
type ObservableBooleanRecord = Observable<BooleanRecord>;
```

#### ObservableBlob

```typescript
type ObservableBlob = Observable<{ fileType: string; blob: Blob }>;
```

#### ObservableStringRecord

```typescript
type ObservableStringRecord<ValueType> = Observable<Record<string, ValueType>>;
```


***

### Operators

#### Populate

Populates the missing values within data provided by observables provided in a key-based record.

It expects a record of Observables that match with the keys of the object. An optional matching function can be presented to define when data should be populated.

```typescript
import { populate } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

of({ hello: 'world' })
	.pipe(
		populate({
			world: () => of('hello'),
			'foo.bar': (data) => of(data.hello),
		})
	)
	.subscribe((result) => {
		// => result: {hello: 'world', world: 'hello', foo: {bar: 'world'}}
	});
```

#### pluckOr

Selects a property from a provided Observable value if exists and emits the property. If the property does not exist, the operator will select the next provided property.

```typescript
import { pluckOr } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

of({ name: undefined, firstName: 'Hello' })
	.pipe(pluckOr('name', 'firstName'))
	.subscribe((result) => {
		// => result: Hello
	});
```

#### pluck

Selects a property from the provided Observable value and emits the property

```typescript
import { pluck } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

of({ name: 'World', firstName: 'Hello' })
	.pipe(pluck('name'))
	.subscribe((result) => {
		// => result: World
	});
```

#### fetchIf

`fetchIf` is an operator that will search for a value through a provided source, and if the value is can be found, will return it. If the value cannot be found, the provided fetch method will be run and the result of said method will be returned.

Aside from a source observable, the `fetchIf` method requires a `search` function that will be used to search for the requested value and a `fetch` function that will be run when the `search` returns `undefined`.

A common use-case for `fetchIf` is to check whether a property already exists within the current state of the application, and when not found it can use an API call to fetch it instead.

```typescript
import { fetchIf } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

fetchIf(
	of([{ id: 'hello' }]),
	(data) => data.find((item) => item.id === 'world'),
	() => of({ id: 'world' })
).subscribe((result) => {
	// => result: {id: 'world'}
});
```

```typescript
import { fetchIf } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

fetchIf(
	of([{ id: 'hello' }]),
	(data) => data.find((item) => item.id === 'world'),
	(data) => of([...data, { id: 'world' }])
).subscribe((result) => {
	// => result: [{id: 'hello' }, {id: 'world'}]
});
```

#### combineBooleans

Combines a series of ObservableBooleans using 'AND' and returns a single ObservableBoolean.

It expects an array of `Observable<boolean>`.

```typescript
import { combineBooleans } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

combineBooleans([of(true), of(false)]).subscribe((result) => {
	// => result: false
});
```

***

### Array operators

A set of operators that work on observables emitting arrays. Each operator returns an empty array when the source emits `undefined`.

#### mapArray

Maps each item in the emitted array using the provided map function.

```typescript
import { mapArray } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

of([{ id: 1 }, { id: 2 }])
	.pipe(mapArray((item) => item.id))
	.subscribe((result) => {
		// => result: [1, 2]
	});
```

#### sortArray

Sorts the emitted array using an optional compare function. When omitted, elements are sorted in ascending order.

```typescript
import { sortArray } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

of([3, 1, 2])
	.pipe(sortArray((a, b) => a - b))
	.subscribe((result) => {
		// => result: [1, 2, 3]
	});
```

#### sliceArray

Returns a slice of the emitted array based on the provided start and end indices.

```typescript
import { sliceArray } from '@ibenvandeveire/rxjs-utils';
import { of } from 'rxjs';

of([1, 2, 3, 4, 5])
	.pipe(sliceArray(1, 4))
	.subscribe((result) => {
		// => result: [2, 3, 4]
	});
```
