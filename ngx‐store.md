## Introduction

`@ibenvandeveire/ngx-store` aims to reduce the boilerplate that comes with `@ngrx`, `@ngrx/effects` and `@ngrx/entity`; whilst still including the benefits of said packages.

Each of the provided utils can be used individually, but we strongly advice to use all three utils as a coherent unit to get the best developers experience.

As mentioned before, `@ibenvandeveire/ngx-store` works in tandem with `@ngrx`. The package aims to optimize the workflow for (complex) projects that currently already use this redux implementation.

With this in mind, our goal is to make this package as flexible as possible. We are aware that existing projects often already have their own approach to their store setup, and therefor we try to provide solutions that can be used when needed. Whilst we strongly suggest using the entire system for the optimal approach, several of our utils are entirely optional. The use of `handleEffect`, `dispatchDataToStore` and the `NgxStoreService` is never mandatory and all utils are opt-in at any stage.

Because of this approach, our implementation has to take into account these constraints and will therefore deviate from the standard redux implementation.

## Installation
```shell
npm install @ibenvandeveire/ngx-store
```

## Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

## Contents

### RXJS

#### Store utils

##### createStoreAssets

In order to reduce the boilerplate of actions, reducers and selectors; and in the effort of creating a coherent store setup, `@ibenvandeveire/ngx-store` uses the `createStoreAssets` util to setup a slice of the store.

A store slice can consists of multiple sub-slices, each one representing data we wish to save in the store. This data can either be in the form of an array, for which we use `EntityStoreAssets`; and other primitives like strings, numbers, objects, records, etc. which we save as `BaseStoreAssets`.

When using the `createStoreAssets`, we first define a type or interface which will represent the store slice we wish to create. This interface will be used by the util internally and is therefor required. An example of this type would be:

```
    type ExampleStoreAssets = {
	    channel: BaseStoreAssets<DataType>;
	    videos: EntityStoreAssets<DataType>;
    };
```

Once we have this type defined, we can use it in the `createStoreAssets` util and assign the correct generators to each sub-slice. These generators will provide a series of default actions, reducers and selectors which you can use throughout your application.

When using the `createBaseStoreAssets` generator, we are presented with the following actions and corresponding reducers:
| Action | |
|--|--|
| set| Sets the provided data in the store |
| loading| Sets the loading state of provided data in the store |
| error| Sets the error state of the provided data in the store |
| clear| Clears the earlier set data from the store |
| effects.set| Dispatches a trigger for a set effect |

On top of that, we get a series of default selectors corresponding with the aforementioned actions.
| Selector | |
|--|--|
| select| Selects the provided data from the store |
| selectLoading| Selects the loading state of provided data from the store |
| selectError| Selects the error state of the provided data from the store |
| selectErrorMessage| Selects the provided error data of the provided data from the store |

When using `createEntityAdapterStoreAssets`, we use `@ngrx/entity` as a base to save data in array form. We strongly suggest using `EntityStoreAssets` for arrays, as `@ngrx/entity` has several optimized methods to handle arrays.

Using `createEntityAdapterStoreAssets` will provide you with the following actions and corresponding reducers.
| Action | |
|--|--|
| set| Sets the provided data in the store |
| add| Adds the provided data to the existing data in the store |
| update| Updates the provided data in the existing data in the store |
| delete| Deletes the provided data from the existing data in the store |
| loading| Sets the loading state of provided data in the store |
| error| Sets the error state of the provided data in the store |
| clear| Clears the earlier set data from the store |
| effects.set| Dispatches a trigger for a set effect |
| effects.add| Dispatches a trigger for an add effect |
| effects.delete| Dispatches a trigger for a delete effect |
| effects.update| Dispatches a trigger for an update effect |

On top of the provided actions and reducers, the util also provides the following selectors.

| Selector           |                                                                     |
| ------------------ | ------------------------------------------------------------------- |
| selectAll          | Selects the provided data from the store                            |
| selectLoading      | Selects the loading state of provided data from the store           |
| selectError        | Selects the error state of the provided data from the store         |
| selectErrorMessage | Selects the provided error data of the provided data from the store |

#### Effects

##### Actions

To support `@ngrx-effects` the generator automatically generates a series of actions that can be used to handle effects. These can be found under the `effects` property, and match the `set, add, update` and `delete` actions.

In order to define the type of the payload of the effect actions, we can pass a secondary type to both the `BaseStoreAssets` and `EntityStoreAssets` (and their respective generators).

A short example can be found here

```ts
interface UserStore extends StoreFlowAssets {
	users: EntityStoreAssets<User, { set: void; add: string }>;
	paging: BaseStoreAssets<string>;
}

export const { actions, reducers, selectors } = createStoreAssets<UserStore>('users', [
	{
		subSlice: 'users',
		generator: createEntityAdapterStoreAssets<User, { set: void; add: string }>,
	},
	{
		subSlice: 'paging',
		generator: createBaseStoreAssets<string>,
	},
]);
```

###### handleEffect

As additional support to effects, the package provides a `handleEffect` operator which will automatically take care of any of the provided actions. By defining which sub-slice we wish to use, the action we wish to handle and the corresponding data source, the `handleEffect` operator will perform all the necessary actions required.

A short example can be found here

```ts
	public fetchUsers$ = createEffect(() => {
		return this.actions$.pipe(
			handleEffect<User[]>(actions.users, 'set', this.userService.fetchUsers)
		);
	});
```

#### dispatchDataToStore

An additional util that works in tandem with the aforementioned store assets is the `dispatchDataToStore` util. Using the assets, the util will automatically handle the loading and error state of the provided data.

A short example can be found here

```
    public  getChannel():  Observable<DataType> {
	    return  dispatchDataToStore(
		    actions.channel,
		    this.httpClient.get<DataType>('test'),
		    this.store
		    );
    }
```

The util returns an Observable for easy further chaining throughout the application.

#### NgxStoreService

Just as the aforementioned `dispatchDataToStore` util, the `NgxStoreService` abstraction works best in tandem with the `createStoreAssets` util.

This abstraction provides easy access to the selectors that were generated by the assets. These are aimed to reduce the boilerplate and create a coherent store setup throughout your entire application. By passing the selector object to the methods, the abstraction will automatically handle the selection.

| method                      |                                                                     |
| --------------------------- | ------------------------------------------------------------------- |
| selectFromStore             | Selects the provided data from the store                            |
| selectLoadingFromStore      | Selects the loading state of provided data from the store           |
| selectErrorFromStore        | Selects the error state of the provided data from the store         |
| selectErrorMessageFromStore | Selects the provided error data of the provided data from the store |

On top of that, the `NgxStoreService` can automatically generate observables for each sub-slice in the provided store. By providing the store interface to the `NgxStoreService` via generics and passing the generated selectors to the constructor, a state object is generated including all the necessary observables.

A short example would be:

```ts
interface StoreState extends StoreFlowAssets {
	isCompleted: BaseStoreAssets<boolean>;
}

export const { actions, reducers, selectors } = createStoreAssets<StoreState>('state', [
	{
		subSlice: 'isCompleted',
		generator: createBaseStoreAssets<boolean>,
	},
]);

@Injectable()
export class StoreStateService extends NgxStoreService<StoreState> {
	constructor(protected readonly store: Store) {
		super(store, selectors);
	}
}

const storeStateService = new StoreStateService(store);

const state = storeStateService.state;
// Contains: isCompleted$, isCompletedLoading$, isCompletedError$ and isCompletedErrorMessage$
```

***

### Signals

As `@ngrx`has provided a Signal based store, `@ibenvandeveire/ngx-store` has provided a similar implementation for SignalStores. This process consists of 4 steps, each documented below.

#### Create store

Starting off, we create a store by providing an interface representing the state that the store has to represent.

```ts
export interface TestState extends NgxSignalStoreState {
	userName: NgxSignalStoreSlice<string>;
	zoos: NgxSignalStoreSlice<string[]>;
	people: NgxSignalStoreSlice<{ id: string; name: string }[]>;
	team: NgxSignalStoreSlice<{ name: string; }[]>;
}
```

In the above example we create a slice for the userName, one for zoos, people and teams. Each slice will have a data property representing the actual data, a loading property and an error property representing the loading and error state of said properties respectively.

Once we defined how the state of the store looks, we create the store using the `createNgxSignalStore` method.

```ts
export const TestStore = createNgxSignalStore<TestState>({
	userName: {
		generator: createNgxSignalStoreSlice<string>,
	},
	zoos: {
		generator: createNgxSignalStoreArraySlice<string[]>,
    selectId: ( item ) => item,
    initialData: ['Hannover Zoo']
	},
	people: {
		generator: createNgxSignalStoreArraySlice<{ id: string; name: string }[]>,
	},
	team: {
		generator: createNgxSignalStoreArraySlice<{ name: string }[]>,
		selectId: (person) => person.name,
	},
});
```

In the above example, we pass the configuration of each slice to the create method, so the store gets created with all the required setup. A configuration unit can have up to three properties, depending on the data it stores.

Every configuration unit has two properties, `generator` and `initialData`. The most obvious of the two is `initialData`, which is the data that will be used to create the state for that slice. When the slice of that state is reset, the slice is also set back to this initial data.

The `generator` property defines which generator we wish to use to create the store slice. Here we have two options `createNgxSignalStoreSlice` and `createNgxSignalStoreArraySlice`, used for non-array and array-based slices respectively. The array-based generator will create several extra methods we can use such as `add`, `remove`, `update` and `prepend`.

If an array type was passed, the configuration item will determine whether a property is defined with the name `id`. If no such property was found in the data, a `selectId` function is required. This function is required as we need a way to uniquely identify an item within the array.

#### Provide store

Once the store is created, we can provide the store to individual components or routes using the `provideNgxSignalStore` method.

```ts
providers: [provideNgxSignalStore(TestStore)]
```

#### Inject store

Once you've provided the store, you can inject it using the `injectNgxSignalStore` method. Whilst we strongly suggest using the `NgxSignalStoreService`, this can be used in case you want to use the store on a component level only.

```ts
public store: NgxSignalStore<StoreState> = injectNgxSignalStore(TestStore);
```

#### Using the store

Once the store has been injected, you can use the store to both view and set the data of the slices. Each slice will have the following properties.

| properties                      |                                                                     |
| --------------------------- | ------------------------------------------------------------------- |
| data            | The actual data of the slice                           |
| loading      | The loading state of the slice           |
| error        | The error state of the slice        |
| set | A method that sets the data of the slice |
| setLoading | A method that sets the loading state of the slice |
| setError | A method that sets the error state of the slice |
| reset | A method that resets the data of the slice to the initial state |
| clear | A method that clears the data of the slice and sets it to undefined|

If the slice was defined with an Array type, additional methods will be available.

| methods                      |                                                                     |
| --------------------------- | ------------------------------------------------------------------- |
| add            | A method that adds one or more items to the data of the slice                          |
| prepend      | A method that adds one or more items to start of the data of the slice          |
| update        | A method that updates an item in the data of the slice        |
| remove | A method that removes an item from the data of the slice |

#### Store service

Instead of injecting the store directly into the component, we suggest using the `NgxSignalStoreService` abstract to create a service that will provide a read only version of the store to the UI.

```ts
@Injectable()
export class StoreService extends NgxSignalStoreService<TestState> {
	constructor() {
    super( TestStore );
	}
}
```

By providing the store in the through the abstract store property, we pass the store to the abstract service. Once this is done, you can use the `state` property on the service which will provide you with a readonly version of the state, which can be passed to your components.

#### DispatchDataToSignalStore

Equal to the RXJS solution, the NgxSignalStore also has a util to dispatch data to the store. The `dispatchDataToSignalStore` works in a similar fashion to the `dispatchDataToStore` method mentioned earlier.

```ts
@Injectable()
export class StoreService extends NgxSignalStoreService<TestState> {
protected override store: NgxSignalStore<TestState> = injectNgxSignalStore(TestStore);

	public sayHello(): Observable<void> {
		return dispatchDataToSignalStore<string>(
			'hello',
			of('Hello there!').pipe(delay(500)),
			this.store
		);
	}
}

```
