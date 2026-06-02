## Introduction

`@ibenvandeveire/ngx-inform` is a collection of Angular flows related to informing end-users such as tooltips, toasts, modals and tours.

At its core, `@ibenvandeveire/ngx-inform` is build to be WCAG and ARIA compliant, and will throw errors whenever the necessary setup has not been provided to ensure said compliance.

## Installation

Install the package first:

```shell
npm install @ibenvandeveire/ngx-inform
```

## Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

## Contents

### Toasts

The `NgxToastService` provides a WCAG/ARIA compliant approach to toasts, with the ability to queue toasts by a waiting, ignore or a bundle strategy.

In order to start using the toasts, we have to provide the toast configuration.

#### Configuration
As a starting point, we provide the necessary configuration to the `NgxToastService`. We **strongly** suggest providing this configuration in the `app.config` file.

```ts
	provideNgxToastConfiguration({
			component: ToastComponent,
			position: 'top-right',
			maxAmount: {
				strategy: 'wait',
				amount: 5,
			},
		}),
```

In the above example, we provide the `ToastComponent` as the component we want to show when displaying a toast. We determine the default position of the toast and a max amount of toasts that can be displayed at the same time is set to 5 toasts, with the remaining toasts being hidden until previous toasts are removed.

The configuration allows for several properties

| Property  |                                                              |
| --------- | ------------------------------------------------------------ |
| position      | Where in the UI we wish to display the toasts |
| component | An implementation of the `NgxToastComponent` used to visualize the toast      |
| autoClose      | An optional value that determines whether a toast automatically closes, by default `true`.                |
| maxTime      | The maximum amount of time the toast gets displayed before being removed, by default and at minimum 5000ms |
| maxAmount      | How many toasts can be shown at the same time and how to handle the remaining toasts, by default there is no maximum |
| animationTime      | The amount of time needed to display the removal animation, by default 300ms |

##### maxAmount
For an optimal user experience, we often want to limit the amount of toasts that are visible on the screen. We can do this by applying three strategies.

First of all, the `ignore` strategy does exactly what it says. Once the limit is met, all subsequent toasts will be ignored regardless of whether they have priority or not.

Secondly, the `wait` strategy will instead of ignoring subsequent toasts once the limit is reached, hide them from the user. Once one or more of the already visualized toasts gets removed, the remaining toast(s) will appear.

A final option, `bundle` works in a similar way as the `wait` strategy, except it requires a component to show the remaining amount of toasts. This `bundler` component will then tell the end-user that there are more toasts available, and will allow them to show them all right away.

#### Service

Once the configuration is provided, the `NgxToastService` can be used to show a toast. The `showToast` method will display a toast for you.

The NgxToast interface has the following properties we can use to leverage the toasts

| Property  |                                                              |
| --------- | ------------------------------------------------------------ |
| text      | The text we want to show in the toast |
| data | An optional set of data we wish to pass to the toast      |
| configuration  | An optional set of configuration we can pass to the toast                |

##### Configuration

When showing a toast, we can overwrite some of the earlier set default configuration for this specific toast. We can overwrite the component by passing a new component or say that we do not want to automatically remove the toast by setting `autoClose` to false.

The extra property `hasPriority` allows us to determine _where_ the toast needs to be entered. By default, the toasts are amended, meaning that the first shown toast will be displayed first and then the newer ones will be added after them. When the `hasPriority` has been set to true, the toast will automatically take the first spot.

#### Components
To visualize the toasts in the application, the `NgxToastService` provides the `NgxToastContainerComponent`. Whilst this isn't necessary, you are able to implement this yourself, for ease of use we suggest providing this component the root of the app.

#### Operators

The `ngxToastOnSuccess` and `ngxToastOnError` operators show a toast when an observable emits a value or errors. They use `inject(NgxToastService)` internally and must run in an [injection context](https://angular.dev/guide/di/dependency-injection-context). When you use them inside a method, pass the service as the second argument.

##### ngxToastOnSuccess

Displays a toast when the source observable emits, then forwards the value unchanged.

```ts
import { Component, inject } from '@angular/core';
import { NgxToastService, ngxToastOnSuccess } from '@ibenvandeveire/ngx-inform';

import { ProfileService } from './profile.service';

@Component({ /* ... */ })
export class ProfileComponent {
	private readonly toastService = inject(NgxToastService);
	private readonly profileService = inject(ProfileService);

	protected saveProfile(data: Profile): void {
		this.profileService.update(data).pipe(
			ngxToastOnSuccess('Your profile was saved.', this.toastService),
		).subscribe();
	}
}
```

##### ngxToastOnError

Displays a toast when the source observable errors, then re-throws the error so your existing error handling still runs.

```ts
import { Component, inject } from '@angular/core';
import { NgxToastService, ngxToastOnError, ngxToastOnSuccess } from '@ibenvandeveire/ngx-inform';

import { ProfileService } from './profile.service';

@Component({ /* ... */ })
export class ProfileComponent {
	private readonly toastService = inject(NgxToastService);
	private readonly profileService = inject(ProfileService);

	protected saveProfile(data: Profile): void {
		this.profileService.update(data).pipe(
			ngxToastOnSuccess('Your profile was saved.', this.toastService),
			ngxToastOnError('Your profile could not be saved.', this.toastService),
		).subscribe();
	}
}
```

***

### Modals

The `NgxModalService` provides a WCAG/ARIA compliant approach to the Angular CDK `Dialog` service. It is important to understand that, unlike the Dialog service of the CDK, `ngx-inform` **will enforce WCAG/ARIA compliance**. Because of that, certain configuration of the CDK Dialog becomes mandatory and other options that would result in incompliance have been disabled.

#### Setup

You can use the `NgxModalService` without any prior setup, but the `ngx-inform` package does provide the ability to provide a global configuration that can be applied for all modals. On top of that, you can provide default modals with your specific configuration.

```ts
provideNgxModalConfiguration({
	closeOnNavigation: true,
	autoClose: true,
	modals: {
		confirm: {
			component: ConfirmModalComponent,
			role: 'alertdialog',
			panelClass: 'panel-confirm',
		},
	},
}),
```

Using the above configuration, we can set several properties that will be applied to the modals globally. These properties are:
| Property | |
| ------------------------- | --------------------------------------------------------------------------------------------------------------- |
| closeOnNavigation | Whether the modal closes on navigation. By default, this is `true` |
| direction | The reading direction of the modal. |
| hasBackdrop | Whether or not we wish to set a backdrop. By default, this is `true`. |
| panelClass | A class set to the `overlay` element. By default, this is an empty array. |
| autoClose | Whether the modal automatically closes after the initial interaction emitted by the `action` output. By default, this is `true`. |

On top of that, by passing a `modals` record, we can define a set preset modals we can use throughout the entire application. We can setup default modals for confirmation, navigating away from a route, etc. Next to overwrites of the global properties above, we can also provide the following properties:

| Property  |                                                              |
| --------- | ------------------------------------------------------------ |
| role      | The ARIA role of the modal, either `dialog` or `alertDialog` |
| component | An implementation of the `NgxModalAbstractComponent`         |
| data      | Any data we wish to provide to the component.                |

#### Implementation

The `NgxModalService` allows for two ways of opening a modal. Either by opening a predefined modal we set in the configuration, or a custom modal by passing a new modal component.

To make the modals ARIA compliant either a `label` or a `labelledById` must be provided. If the role of a modal was set to `alertdialog`, the `describedById` property is also required. If no element with the provided id was found in the modal, the `ngx-inform` package will throw an error.

When opening a modal we can overwrite all the globally and modal-specific configuration using the same properties as mentioned earlier. On top of that, we can set several other properties. These properties are:

| Property         |                                                                                                                                                                                                                                                                                |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| injector         | Injector used for the instantiation of the component to be attached. If provided, takes precedence over the injector indirectly provided by ViewContainerRef.                                                                                                                  |
| viewContainerRef | Where the attached component should live in Angular's logical component tree. This affects what is available for injection and the change detection order for the component instantiated inside of the dialog. This does not affect where the dialog content will be rendered. |
| restoreFocus     | Whether the dialog should restore focus to the previously-focused element upon closing. By default, this is `true`                                                                                                                                                             |
| autoFocus        | Where the dialog should focus on open. By default, this is `true`                                                                                                                                                                                                              |

##### Predefined modal

If we set a predefined modal, we can now call said modal using the `open` method on `NgxModalService`.

```ts
this.modalService
	.open<'Confirm' | 'Deny'>({
		type: 'confirm',
		describedById: 'confirm-button',
		labelledById: 'confirm-label',
		data: {
			title: 'Please confirm your actions!',
		},
	})
	.pipe(
		tap((action) => {
			if (action === 'Confirm') {
				// Perform confirm logic
			}

			// Perform non-confirm logic
		})
	)
	.subscribe();
```

##### Custom modal

We can always create a custom modal for feature-specific use-cases. We do this by providing a component.

```ts
this.modalService
	.open<'Test'>({
		component: ModalComponent,
		label: 'Modal',
		role: 'dialog',
	})
	.pipe(
		tap((action) => {
			if (action === 'Test') {
				console.log('Hello!');
			}
		})
	)
	.subscribe();
```

#### Operators

The `openNgxModal` operator opens a modal when the source observable emits and maps the stream to the action returned by the modal. Like the toast operators, it must run in an injection context, or you can pass `NgxModalService` as the second argument.

##### openNgxModal

A typical use-case is to confirm a destructive action before calling the API.

```ts
import { Component, inject } from '@angular/core';
import { filter, of, switchMap } from 'rxjs';
import { NgxModalService, openNgxModal } from '@ibenvandeveire/ngx-inform';

import { UserService } from './user.service';

@Component({ /* ... */ })
export class UserDetailComponent {
	private readonly modalService = inject(NgxModalService);
	private readonly userService = inject(UserService);

	protected deleteUser(userId: string): void {
		of(userId).pipe(
			openNgxModal<'Confirm' | 'Deny'>({
				type: 'confirm',
				labelledById: 'confirm-label',
				describedById: 'confirm-description',
				data: { message: 'This user will be permanently removed.' },
			}, this.modalService),
			filter((action) => action === 'Confirm'),
			switchMap((id) => this.userService.delete(id)),
		).subscribe(() => {
			// Navigate away or refresh the list
		});
	}
}
```

***

### Tooltips

The `ngxTooltip` directive aims to add a customizable ARIA compliant tooltip to any component.

#### Setup

In order to display a tooltip, we need to provide a default configuration which the directive will use. This includes two properties, the required `component` property and the optional `defaultPosition` property.

```ts
providers: [
	provideNgxTooltipConfiguration({
		component: MyToolTipComponent,
		defaultPosition: 'right',
	}),
];
```

The `ngxTooltip` directive allows you to add your own component with your own styling as a tooltip. In order for the tooltip to be ARIA compliant this component must extend the `NgxTooltipAbstractComponent`.

The `defaultPosition` can be used to overwrite the default position for all tooltips. By default, this is `above`.

##### Implementation

###### TooltipComponent

As mentioned earlier, `ngxTooltip` does not come with a predefined component to render the tooltip. We provide one by setting up our own tooltip component.

```ts
import { Component } from '@angular/core';
import { NgxTooltipAbstractComponent } from '@ibenvandeveire/ngx-inform';

@Component({
	selector: 'tooltip',
	template: `<p [innerHtml]="text"></p>`,
	styleUrl: './tooltip.component.scss',
	standalone: true,
})
export class TooltipComponent extends NgxTooltipAbstractComponent {}
```

The `NgxTooltipAbstractComponent` comes with several properties we can use for further styling or handling. The `position` property will return the set position by the tooltip (being `above`, `below`, `left` and `right`), whilst the `positionClass` property will automatically set a class on the tooltip to effectively handle margins, arrows, or other styling. These classes are `ngx-tooltip-position-above`, `ngx-tooltip-position-below`, `ngx-tooltip-position-left` and `ngx-tooltip-position-right`.

###### NgxTooltip

Once we've defined and provided our component, we can add the tooltip to any existing element. There is only one required input, the `ngxTooltip` input that represents the text we wish to provide to the tooltip.

By default, for accessibility, the directive adds a generated UUID id to the component. If you want to replace this with a custom id, you can overwrite this using `ngxTooltipId`. Be aware that **every id should be unique** to be ARIA compliant.

```html
<h1 ngxTooltip="This is a tooltip!" ngxTooltipId="title_1">Title 1</h1>
```

On top of these two inputs, we have two additional inputs, being `ngxTooltipComponent` and `ngxTooltipPosition`. Both allow to overwrite the default configurations that were set earlier, by replacing the default tooltip component and positions respectively with custom inputs.

```html
<h1
	ngxTooltip="This is a tooltip!"
	ngxTooltipId="title_1"
	ngxTooltipPosition="right"
	[ngxTooltipComponent]="MyCustomTooltipComponent"
>
	Title 1
</h1>
```

When you wish to disable a tooltip and thus prevent it from being shown, you can use the `ngxTooltipDisabled` property. By default, this property is `false`.

***


### Tour

The implementation of the tour consists of a three individual parts, being the `NgxTourService`, the `NgxTourItemDirective` and the `NgxTourStepComponent` abstract class.

#### Setup

`ngx-tour` uses the Angular CDK so it does require an initial setup in order for it to be used properly throughout the application. The following styles need to be imported at root level in order to function correctly.

```scss
@import '@angular/cdk/overlay-prebuilt.css';
```

Throughout the tour, we want to visualize individual steps to the user, usually including a way to navigate between the steps of the tour.

In order to do that, we need to provide a default component that is an implementation of the `NgxTourStepComponent` abstract. We do this by using the `provideNgxTourConfiguration` util in our main app providers array.

```ts
// main
providers: [...provideNgxTourConfiguration(CustomTourStepComponent)];
```

Using this provider, it is possible to provide either a custom component, or a configuration object. This object contains the following properties:

| NgxTourTokenConfiguration |                                                                                                                      |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| component                 | The default component of the entire tour. This can be overridden in individual steps as specified later on.          |
| offset                    | An object that consists of an optional `top` and `bottom` key. These specify the offset of the cutout on the y-axis. |

```ts
// main
providers: [
	...provideNgxTourConfiguration({
		component: CustomTourStepComponent,
		offset: { top: 10, bottom: 13 },
	}),
];
```

##### NgxTourService

The core of the tour is the `NgxTourService`, which is a singleton service that handles all tour related methods and observables.

We define a tour by providing an array of tour steps to the tour service and running the `startTour` method. At it's core, a tour step only has two required properties, being `title` and `content`.

```ts
this.tourService.startTour([{ title: 'Hello', content: 'World' }]).subscribe();
```

By default, this step will be rendered in the middle of the screen. Of course, in real world applications, we want to render the step next to a highlighted element. We can do this using by adding the `tourItem` tag of the `NgxTourItemDirective` to an element, and provide the tag to the step. By doing so, the tour will locate the item, and attach the step to it.

```html
<p tourItem="helloWorld">Hello world!</p>
```

```ts
this.tourService
	.startTour([
		{
			title: 'Hello',
			content: 'World',
			tourItem: 'helloWorld',
		},
	])
	.subscribe();
```

Now whenever the tour navigates, it will try to find the provided element and attach the step to this element. We can provide where we want to render this step by passing a `position`, which can be `above`, `left`, `right` or `below`. By default, this is `below`.

When highlighting a step, the service automatically provides a cutout in the backdrop around the element to highlight it. By default, this cutout has a margin of 5px, but this can be overwritten by using the `cutoutMargin` property.

```ts
this.tourService
	.startTour([
		{
			title: 'Hello',
			content: 'World',
			tourItem: 'helloWorld',
			position: 'above',
			cutoutMargin: 10,
		},
	])
	.subscribe();
```

Sometimes, elements in the UI require some time before they're visible, for instance because we're waiting for a loading spinner. We can add an optional amount of time we wish to wait before the tour skips the current steps and moves on to the next step. This can be provided by the `delay` property. By default, the tour service will wait 100 ms before moving on to the next step.

```ts
this.tourService
	.startTour([
		{
			title: 'Hello',
			content: 'World',
			tourItem: 'helloWorld',
			delay: 2000,
		},
	])
	.subscribe();
```

`ngx-tour` also allows for actions to be run throughout the tour. For each step, we have the ability to run provided functions before, when and after an element is visible. We can do this by providing a `beforeVisible`, `onVisible` and `afterVisible` method respectively. This can be useful for use cases where we want to route during the tour.

```ts
this.tourService
	.startTour([
		{
			title: 'Hello',
			content: 'World',
			tourItem: 'helloWorld',
			beforeVisible: () => {
				this.router.navigate(['second-page']);
			},
			onVisible: (step, index) => {
				return this.analyticsService.sentEvent({ stepReached: index });
			},
			afterVisible: () => {
				this.router.navigate(['third-page']);
			},
		},
	])
	.subscribe();
```

Individual steps in the tour can be further customized with several properties, `component`, `disableBackdrop`, `data`, `stepClass` and `offset`.

First of, we can override the default component with a custom one using the `component` property. This is useful in use-cases where we want to have a step look completely different from the default step, like for instance an introduction step.

Using `disableBackdrop` and `stepClass` we can have even more visual control over the step, by either disabling the backdrop or attaching a custom class to the step using the properties respectively.

Additionally, we can pass extra data to a step by using the `data` property. This allows for full customizability beyond the default title and content properties.

Finally, we can specify an `offset` on the y-axis for each step. When specified, it will override the global config in the _main.ts_ provider. If the element should be shifted down by 90 pixels (before browser zoom calculations), `top: 90` can be specified. The inverse logic applies to the bottom property.

```ts
this.tourService
	.startTour([
		{
			title: 'Hello',
			content: 'World',
			stepClass: 'this-is-my-custom-class',
			component: SpecialIntroductionStepComponent,
			disableBackdrop: true,
			data: { userName: 'Mark' },
			offset: { top: 0 },
		},
	])
	.subscribe();
```

Next to the tour, we can also provide a closing function and a startIndex to the `startTour` method. This can be used to route back to the start page whenever a user has gone through a tour or can allow us to start a tour at a specific index.

```ts
this.tourService.startTour(
    [...],
    (step, index) => {
        return this.analyticsService.tourStoppedAt(index);
    },
    2
    ).subscribe()
```

Finally, the `NgxTourService` also provides a set of Observables we can listen to. Using `tourStarted$` and `tourEnded$` respectively, we can listen to the start and/or end of the tour.

Using `currentStep$`, `currentIndex$`, `previousStep$` and `currentTour$`, we can listen to the states of the current step, the previous step and the currently displayed tour.

##### NgxTourItemDirective

The `NgxTourItemDirective` is used to highlight elements during the tour. Simply using the `tourItem` tag will match the provided input with the corresponding step.

When an item is highlighted, the item also gets the `ngx-tour-item-active` class.

##### NgxTourShowWhenDirective

The `ngxTourShowWhen` directive renders a part of the template based on a condition and whether a tour is currently active. This is useful to show alternative content during a guided tour.

```html
<ng-container *ngxTourShowWhen="showTourPreview">
	<p>Preview layout shown while the tour is active.</p>
</ng-container>
```

##### NgxTourStepComponent

The `NgxTourStepComponent` presents us with 7 Inputs and one Output we need to handle the tours.

By default, the two most important Inputs are `title` and `content`, which correspond with the two data properties we passed in the step. Additionally, the amount of steps in the tour and the current index of the step can be visualized using `amountOfSteps` and `currentIndex`. To maximize customisability, we can also pass a `data` property to the component. This data can be anything, and can be used to enrich a step.

For accessibility reasons it is important that there is an element in the tour-step that has the tag `#stepTitle`. By doing so, the package will automatically set the correct `aria-labbeledby` properties.

The `position` and `stepClass` inputs are used to automatically set classes to the tour step, but can still be used freely. By default, the tour step component always gets the `ngx-tour-step` class, depending on its position it will also have a corresponding `ngx-tour-step-position-left|right|below|above` class. The step class will be set automatically as well.

In order to navigate through the tour and close it when needed, the component has an Output called `handleInteraction` that takes three possible states, being `next`, `back` and `close`. Each of these interactions will continue the tour, go back in the tour or close the tour respectively.

#### Operators

These operators integrate tours into observable flows. They rely on `inject()` and must be used in an injection context (for example a class field initializer or `constructor`).

##### startNgxTour

Starts a tour when the source observable emits and forwards the original value when the tour completes.

```ts
import { Component, inject } from '@angular/core';
import { NgxTourService, startNgxTour } from '@ibenvandeveire/ngx-inform';

import { OnboardingService } from './onboarding.service';

@Component({ /* ... */ })
export class DashboardComponent {
	private readonly tourService = inject(NgxTourService);
	private readonly onboardingService = inject(OnboardingService);

	constructor() {
		this.onboardingService.shouldStartTour$.pipe(
			startNgxTour(
				[
					{
						title: 'Your dashboard',
						content: 'Here you see an overview of your key metrics.',
						tourItem: 'dashboard-header',
					},
					{
						title: 'Reports',
						content: 'Open a report from this section.',
						tourItem: 'reports-link',
						position: 'below',
					},
				],
				undefined,
				0,
				this.tourService,
			),
		).subscribe();
	}
}
```

##### useMockDataDuringTour

During a tour, we might want to show different data in our views so the layout fits the guided steps. Provide mock data to the operator; while the tour is active, that data is emitted instead of the real stream.

```ts
import { Component, inject } from '@angular/core';
import { useMockDataDuringTour } from '@ibenvandeveire/ngx-inform';

import { ChartService } from './chart.service';

@Component({ /* ... */ })
export class SalesChartComponent {
	private readonly chartService = inject(ChartService);

	protected readonly chartData$ = this.chartService.data$.pipe(
		useMockDataDuringTour({ labels: ['Jan', 'Feb', 'Mar'], values: [12, 19, 8] }),
	);
}
```

This operator only works within an injection context and cannot be used inside arbitrary methods.

#### Known issues
##### Navigation

When the tour requires routing between multiple pages, we suggest including an `onClose` function that routes back to the original page when the tour closes. This ensures that the tour will go back to the initial page, regardless of where the user decides to close the tour.

It should be noted though, that this can sometimes cause issues with the changeDetection, of which we currently don't have an in-package solution. The current fix is to run the change detection manually after the routing, which can be done in the `onClose` function.

```ts
this.tourService.startTour(
    [...],
    () => {
        return from(this.router.navigate([''])).pipe(
            tap(() => {
                this.cdRef.detectChanges();
            })
        );
    }
)
```

##### Auto scroll

The `NgxTourService` will always try to make sure the active element is visible. For this, we use the [scrollIntoView()](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView) method. It is possible that this will fail in case the previous element is not found.

A solution would be to implement a custom scrolling method to scroll the viewport until the desired element is centered.

***

## Mocks

For testing purposes, `@ibenvandeveire/ngx-inform` provides mocks for the inform services.

| Mock | Description |
| ---- | ----------- |
| `NgxToastServiceMock` | A mock implementation of the `NgxToastService` |
| `NgxModalServiceMock` | A mock implementation of the `NgxModalService` |
| `NgxTooltipServiceMock` | A mock implementation of the `NgxTooltipService` |
| `NgxTourServiceMock` | A mock implementation of the `NgxTourService` |

```ts
import { NgxToastServiceMock } from '@ibenvandeveire/ngx-inform';

TestBed.configureTestingModule({
	providers: [NgxToastServiceMock(jest.fn())],
});
```
