## Introduction
This library provides several independent utilities that form the base of the Angular based `@ibenvandeveire` packages.

## Installation

Install the package first:

```shell
npm install @ibenvandeveire/ngx-core
```

## Versioning

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

## Content

### NgxWindowService
This service uses the `DOCUMENT` injection-token to provide several methods to access both document and window and related information.
It is convenient for using the document or window without breaking SSR.

#### Properties

##### width$

The window-service exposes a `width$` observable to get the window-width. It defaults to `1200` when no window is defined.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	public windowWidth$: Observable<number>;

	constructor(private windowService: NgxWindowService) {
		this.windowWidth$ = this.windowService.width$;
	}
}
```

##### scrollingUp$

The window-service exposes a `scrollingUp$` observable to know whether the user is scrolling up (`true`) or down (`false`).

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);
	public scrollingUp$: Observable<boolean> =this.windowService.scrollingUp$;
}
```

##### currentScrollPosition

The window-service exposes a `currentScrollPosition` property that contains the current scroll position after `handleContentScroll` has been called.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {

	private readonly windowService: NgxWindowService = inject(NgxWindowService);
	public currentScrollPosition: number =this.windowService.currentScrollPosition;
}
```

##### currentScrollPosition$

The window-service also exposes a `currentScrollPosition$` observable that emits whenever the current scroll position changes.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);
	public currentScrollPosition$: Observable<number> =this.windowService.currentScrollPosition$;
}
```

##### window

The window-service exposes the `window` property which is a link to the `Window` object.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);
	public window: Window =this.windowService.window;
}
```

##### document

The `Document` object is not exposed directly. Use `runInBrowser` or `hasDocument` to work with the document in a SSR-safe way (see the methods section below).

#### Methods

##### scrollTo

A `scrollTo` method is provided to scroll to a position on the page. When there is no window, it will do nothing.

The offset is set to `0` by default so triggering the method without a value will scroll to the top of the page.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);

	public somethingHappened(): void {
		this.windowService.scrollTo(500);
	}
}
```

##### hasDocument

The `hasDocument`-method is provided to check if there is a document.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);

	public aCoolMethod(): void {
		if (this.windowService.hasDocument()) {
			// do something that depends on the document.
		}
	}
}
```

##### isBrowser

The `isBrowser`-method is provided to check if the current platform is a browser.

It uses the `isPlatformBrowser` method with the `PLATFORM_ID` injection-token internally.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);

	public aCoolMethod(): void {
		if (this.windowService.isBrowser()) {
			// do something that depends on the browser.
		}
	}
}
```

##### runInBrowser

The `runInBrowser`-method is provided to run a specific callback only when in the browser.

The callback has access to the window and the document elements provided in its parameters.

```typescript
import { NgxWindowService } from '@ibenvandeveire/ngx-core';

export class YourComponent {
	private readonly windowService: NgxWindowService = inject(NgxWindowService);

	public aCoolMethod(): void {
		this.windowService.runInBrowser(({ browserWindow, browserDocument }) => {
			// Do something with the browser window or document
		});
	}
}
```

***

### simpleChangeHasChanged

The `simpleChangeHasChanged` util checks whether a given `SimpleChange` from `ngOnChanges` has actually changed. It compares the previous and current value using JSON serialization.

```typescript
import { simpleChangeHasChanged } from '@ibenvandeveire/ngx-core';

export class YourComponent implements OnChanges {
	public ngOnChanges(changes: SimpleChanges): void {
		if (simpleChangeHasChanged(changes.layoutType)) {
			// React to the layoutType change
		}
	}
}
```

***

### Testing Mocks

To simplify unit testing of components and services that rely on `NgxWindowService`, the package provides mock helpers compatible with both Jest and Jasmine.

#### NgxWindowServiceMock

`NgxWindowServiceMock` provides a mock implementation of `NgxWindowService`. You pass a spy function (such as `jest.fn()`) and an optional default width (defaults to `1200`).

```typescript
import { NgxWindowServiceMock } from '@ibenvandeveire/ngx-core';

const mockWindowService = NgxWindowServiceMock(jest.fn(), 1440);
```

#### NgxWindowMock & NgxDocumentMock

You can also create standalone mocks for window and document objects using `NgxWindowMock` and `NgxDocumentMock`.

```typescript
import { NgxWindowMock, NgxDocumentMock } from '@ibenvandeveire/ngx-core';

const windowMock = NgxWindowMock(jest.fn());
const documentMock = NgxDocumentMock(jest.fn());
```

