## Introduction

`@ibenvandeveire/ngx-utils` seeks to provide easy to use and to customize solutions to common use-cases. Each of these solutions can be used independently and are meant to enhance both the developer and the user experience of the application.

This package comes with a wide array of pipes, directives, services, types and abstracts. New implementations are added on a regular basis.

## Installation

Install the package first:

```shell
npm install @ibenvandeveire/ngx-utils
```

## Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

## Contents

### Storage 


The `NgxStorageService` provides a SSR proof Observable approach to both session- and localStorage. It allows for listing to change events on specific properties or on the entire storage.

## Approach

In order to provide an Observable based approach to both the session- and localStorage, the session provides a `localStorage` and a `sessionStorage` object that offer custom methods that will also emit to the corresponding Observables. Data that was set to the session- or localStorage on the window directly will not be represented in the Observable.

On top of an Observable based approach, the new `localStorage` and `sessionStorage` implementations will automatically parse the data to a string when saving it to the window session- or localStorage, and will return the parsed value back when calling either `getItem` or `getItemObservable`.

The service is also SSR proof, and will prevent any actions from occurring when not in the browser.

## Properties

### localStorage/sessionStorage

The `localStorage` and `sessionStorage` objects of the `NgxStorageService` provide an Observable based approach to storage.

If we want to get an item from the storage, we can either use `getItem` or `getItemObservable` if we want the real time value vs an Observable respectively.

Using `setItem` and `removeItem` will set and remove an item in/from the storage respectively, and will emit an event on the `storageEvents$` Observable.

When using `clear`, the entire storage will be cleared, the Observables that were fetched using `getItemObservable` will be completed and an event will be emitted on the `storageEvents$` observable.

```typescript
import { NgxStorageService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private storageService: NgxStorageService) {
		storageService.localStorage.setItem('Hello', { world: true });
		storageService.sessionStorage.setItem('Hello', { world: true });
	}
}
```

### storageEvents$

The `storageEvents$` property is an Observable that will emit a `NgxStorageEvent` whenever the session- or localStorage was updated (set or remove) or cleared.

```typescript
import { NgxStorageService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private storageService: NgxStorageService) {
		storageService.storageEvents$.subscribe(console.log);
		// logs: {type: 'update', oldValue: undefined, newValue: {world: true}, key: 'Hello', storage: 'local'}
		storageService.localStorage.setItem('Hello', { world: true });
	}
}
```


***

### Broadcast Channel
This `NgxBroadcastChannelService` service wraps around the [BroadcastChannel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API) and provides some handy functionality on top of some safety measures. It takes SSR into account and will only create channels while in the browser.

It holds a Record of potential BroadcastChannels with the key being their name. By doing this, multiple channels can exist within the same application simultaneously.

#### Methods

##### initChannel

The `initChannel` method will create a new BroadcastChannel with the given name.

```typescript
import { NgxBroadcastChannelService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private readonly broadcastChannelService: NgxBroadcastChannelService) {}

	public ngOnInit(): void {
		this.broadcastChannelService.initChannel('your-channel-name');
	}
}
```

###### Safety

The `initChannel` uses the `NgxWindowService` check to ensure it only runs in the browser, taking SSR into account as the BroadcastChannel API is not available in node by default.

If the channel already exists, it will return the existing channel to avoid overriding existing channels and listeners.

If a name is not provided, it will early return and log an error:

```
NgxUtils: There was an attempt to initialize a BroadcastChannel without providing a name.
```

##### closeChannel

The `closeChannel` will close a channel with the given name.

```typescript
import { NgxBroadcastChannelService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private readonly broadcastChannelService: NgxBroadcastChannelService) {}

	public ngOnInit(): void {
		// Open up a channel for this component OnInit.
		this.broadcastChannelService.initChannel('your-channel-name');
	}

	public ngOnDestroy(): void {
		// Close the created channel OnDestroy.
		this.broadcastChannelService.closeChannel('your-channel-name');
	}
}
```

###### Safety

If the channel does not exist on the Record or the name is not provided, it will early return.

##### postMessage

The `postMessage` method will post a message to a channel with the given name.

```typescript
import { NgxBroadcastChannelService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private readonly broadcastChannelService: NgxBroadcastChannelService) {}

	public ngOnInit(): void {
		// Open up a channel for this component OnInit.
		this.broadcastChannelService.initChannel('your-channel-name');
	}

	public ngOnDestroy(): void {
		// Close the created channel OnDestroy.
		this.broadcastChannelService.closeChannel('your-channel-name');
	}

	public sendContextMessage(message: string): void {
		// Send a message through the channel.
		this.broadcastChannelService.postMessage('your-channel-name', message);
	}
}
```

###### Safety

If the channel does not exist on the Record or the name is not provided, it will early return and log an error to give a notice.

```
NgxUtils: There was an attempt to post a message to a channel without providing a name or the selected channel does not exist. The included message was:
```

_This warning will include the message that has been included to give a better understanding of what message was not sent._

##### selectChannelMessages

The `selectChannelMessages` method will return a subscription wrapped around the `message` event of the channel with the given name.

```typescript
import { NgxBroadcastChannelService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private readonly broadcastChannelService: NgxBroadcastChannelService) {}

	public ngOnInit(): void {
		// Open up a channel for this component OnInit.
		this.broadcastChannelService.initChannel('your-channel-name');

		this.broadcastChannelService.selectChannelMessages('your-channel-name').subscribe({
			// Handle the message event.
			next: (message: MessageEvent) => {
				console.log(message.data);
			},
			// When the channelName is not provided, an EMPTY is returned to not break the subscription.
			complete: () => {
				console.log('No channelName provided to the selectChannel method');
			},
		});
	}

	public ngOnDestroy(): void {
		// Close the created channel OnDestroy.
		this.broadcastChannelService.closeChannel('your-channel-name');
	}

	public sendContextMessage(message: string): void {
		// Send a message through the channel.
		this.broadcastChannelService.postMessage('your-channel-name', message);
	}
}
```

###### Safety

If the channel does not exist on the Record or the name is not provided, it will early return an `EMPTY` and log an error.

```html
NgxUtils: There was an attempt to select a BroadcastChannel's messages without providing a name or
the selected channel does not exist.
```

##### selectChannelMessageErrors

The `selectChannelMessageErrors` method will return a subscription wrapped around the `message` event of the channel with the given name.

```typescript
import { NgxBroadcastChannelService } from '@ibenvandeveire/ngx-utils';

export class YourComponent {
	constructor(private readonly broadcastChannelService: NgxBroadcastChannelService) {}

	public ngOnInit(): void {
		// Open up a channel for this component OnInit.
		this.broadcastChannelService.initChannel('your-channel-name');

		this.broadcastChannelService.selectChannelMessageErrors('your-channel-name').subscribe({
			// Handle the message event.
			next: (messageError: MessageEvent) => {
				console.log(messageError.data);
			},
			// When the channelName is not provided, an EMPTY is returned to not break the subscription.
			complete: () => {
				console.log('No channelName provided to the selectChannel method');
			},
		});
	}

	public ngOnDestroy(): void {
		// Close the created channel OnDestroy.
		this.broadcastChannelService.closeChannel('your-channel-name');
	}

	public sendContextMessage(message: string): void {
		// Send a message through the channel.
		this.broadcastChannelService.postMessage('your-channel-name', message);
	}
}
```

###### Safety

If the channel does not exist on the Record or the name is not provided, it will early return an `EMPTY` and log an error.

```html
NgxUtils: There was an attempt to select a BroadcastChannel's message errors without providing a
name or the selected channel does not exist.
```

***

### Media query

> [!Warning]
> The `NgxMediaQueryService` in `@ibenvandeveire/ngx-utils` is deprecated and will be removed in the next major release. Use the `NgxMediaQueryService` from `@ibenvandeveire/ngx-layout` instead.

The layout `NgxMediaQueryService` provides a SSR proof Observable approach to media query changes. Register queries with `provideNgxMediaQueries` in your root providers, or call `registerQuery` at runtime. Use `matchesQuery` to observe whether a query (or set of queries) currently matches.

```typescript
import { provideNgxMediaQueries } from '@ibenvandeveire/ngx-layout';

providers: [
	provideNgxMediaQueries([
		{ id: 'mobile', query: '(max-width: 768px)' },
		{ id: 'desktop', query: '(min-width: 769px)' },
	]),
];
```

```typescript
import { NgxMediaQueryService } from '@ibenvandeveire/ngx-layout';

export class YourComponent {
	public isMobile$ = inject(NgxMediaQueryService).matchesQuery('mobile');

	constructor() {}
}
```


***


### Queryparams and form sycing
The `NgxQueryParamFormSyncComponent` allows you to sync queryParams with a form provided in the component.

An ideal use-case for this component is filtered views that keep the selected filters in queryParams. This abstraction ensures that both the visual filters and the url stay in sync. This way the url can be shared, and the view will be filtered as shared.

#### Methods

When implementing the `NgxQueryParamFormSyncComponent`, there is only one method that requires implementation, being the `initForm` method. This method should return a form that will be used to store the queryParams in the component.

The component also provides a `clearData` method that will automatically clear the form.

#### Optional methods

Optionally, you want to interact with the changes in the form, like dispatching the data to a store. By implementing the optional `handleDataChanges` method, you can listen to these changes and handle them accordingly. It is very important to **not** subscribe to an Observable in this method, as it within itself is already used within a subscription.

Sometimes, certain data cannot be put in the queryParams without being scrambled first. This can be useful in situations in which some of the items in the queryParams are protected by GDPR, but you still wish to be able to share the url to a filtered view. In order to handle these situations, we provide the optional methods `scrambleParams` and the `unscrambleParams`, in which you can provide an implementation to scramble these items before sending them to the url.

#### Example

```ts
import { scrambler, unscrambler } from 'ngx-random-package';

interface Filters {
	searchQuery: string;
	sorting: string;
}

interface FiltersForm {
	searchQuery: FormControl<string>;
	sorting: FormControl<string>;
}

@Component({
	selector: 'table-view',
	templateUrl: './survey.component.html',
})
export class TableViewComponent extends NgxQueryParamFormSyncComponent<
	Filters,
	FormGroup<FiltersForm>
> {
	constructor(
		readonly route: ActivatedRoute,
		readonly router: Router,
		readonly storeService: NgxStoreService
	) {
		super(route, router);
	}

	initForm(): FormGroup<FiltersForm> {
		return new FormGroup({
			searchQuery: new FormControl<string>(),
			sorting: new FormControl<string>(),
		});
	}

	handleDataChanges(value: Filters) {
		this.storeService.setFilters(value);
	}

	scrambleParams(value: Filters) {
		return {
			...value,
			sorting: scrambler(value.sorting),
		};
	}

	unscrambleParams(value: Filters) {
		return {
			...value,
			sorting: unscrambler(value.sorting),
		};
	}
}
```

***

### Focus click

The FocusClickDirective provides an a11y friendly click handler.

This directive replaces the default `click` directive and allows the user to execute
the `click` event by clicking the mouse **and** by using the `enter` key on focus.

***

### Pipes

#### BTW

The `BtwPipe` will format Belgian VAT numbers.

For example
`474603875` will format to `474.603.875`.

#### IBAN

The `IbanPipe` will format an IBAN number.

For example BE62510007547061 will format to BE62 5100 0754 7061.

#### Observers

The `HasObserversPipe` will check if an Output property has observers.

#### Replace elements

The `ngxReplaceElements` pipe will provide a way to transform a string that contains one or more parts that need an Angular component by taking advantage of Angular web components.

This can be useful in combination with translation strings that require in-app links or WYSIWYG content from an external source.

##### Set up

The pipe requires a couple of things to be provided before it can be used.

First, create a component that will be used to replace your target:

```typescript
@Component({
	selector: 'link',
	template: '<a [routerLink]="link"></a>',
})
export class LinkComponent {
	// Keep in mind that Angular's innerHTML & outerHTML will convert attributes to lower casing.
	// This input property will need to be lowercased to make this work.
	@Input() public link: string;
}
```

Then register it as a web component in your `app.component.ts`:

```typescript
@Component({
	//...
})
export class AppComponent {
	constructor(
		// ...
		private readonly windowService: NgxWindowService,
		private readonly injector: Injector
	) {
		// Note that we are using our WindowService (ngx-core) to avoid SSR issues.
		if (this.windowService.isBrowser()) {
			const linkComponent = createCustomElement(LinkComponent, { injector: this.injector });

			customElements.define('ngx-link', linkComponent);
		}
	}
}
```

Lastly set up the global config in your root provider array:

```typescript
providers: [
	//...
	provideNgxReplaceElementsConfiguration({
		link: {
			element: 'ngx-link',
			selector: 'a[data-link-id={{id}}]',
			includeInnerHtml: true,
		},
		image: {
			element: 'ngx-image',
			selector: 'img[data-link-id={{id}}]',
		},
	}),
];
```

For each element we want to register, we define the WebComponent name using the `element` property. In order to be able to select an item to replace later on in the text, we create a `selector`. This selector should **always** include a part to identify the id, being `{{id}}`.

If we wish to use the original innerHTML of the element whilst replacing, we can do so by setting `includeInnerHtml` to true.

##### Using the pipe

When the web component is set up, you can start using the pipe.

First set up anchors in your input string:

```text
"This is a text with a <a data-link-id='someUniqueId'>link</a>."
```

The `someUniqueId` will be used by the pipe to find and replace your link element so make sure that each anchor within your translation has a unique identifier.

Within the template you can now provide the string and transform it like this:

```html
<p
	[innerHTML]="string | ngxReplaceElements : [{
    id: 'someUniqueId',
    elementId: link,
    data: {
        link: 'somewhere/in/the/app'
    }
}]"
></p>
```

Whilst `id` refers to the id in the string, `elementId` refers to the element we have configured in the configuration.

The `data` property can be used to set the inputs of our provided WebComponent. We once again want to stress that due to the nature of WebComponents, these properties can only have lowercase keys.


#### Transform
The `TransformPipe` will transform a given value with the provided transform-function.

***

### simpleChangeHasChanged

The `simpleChangeHasChanged` util checks whether a given `SimpleChange` from `ngOnChanges` has actually changed. It compares the previous and current value using JSON serialization.

```typescript
import { simpleChangeHasChanged } from '@ibenvandeveire/ngx-utils';

export class YourComponent implements OnChanges {
	public ngOnChanges(changes: SimpleChanges): void {
		if (simpleChangeHasChanged(changes.someInput)) {
			// React to the change
		}
	}
}
```

***

### Mocks

For testing purposes, `@ibenvandeveire/ngx-utils` provides mocks for services that are commonly used in specs.

| Mock | Description |
| ---- | ----------- |
| `NgxStorageServiceMock` | A mock implementation of the `NgxStorageService` |
| `NgxBroadcastChannelServiceMock` | A mock implementation of the `NgxBroadcastChannelService` |

```typescript
import { NgxStorageServiceMock } from '@ibenvandeveire/ngx-utils';

TestBed.configureTestingModule({
	providers: [NgxStorageServiceMock],
});
```
