# Introduction
In an ever more complex world, modern day applications need to visualize complex datasets in a way that is both easy to understand and easy to interact with. The `ngx-layout` package aims to provide an answer to both common and more complex use-cases, enhancing both the user and the developer experience!

Designed to adapt to your individual needs, this layout package comes with little to no styling up front. Using this approach, there are less restrictions for developers to adjust the styling to your visual identity.

# Installation

Install the package first:

```shell
npm install @studiohyperdrive/ngx-layout
```

# Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

# Contents

## Mobile layout

`NgxMobileLayoutComponent` is an opinionated service-based solution to handling a mobile layout with a header, optional navigation and footer and a flyout ; consisting of a four-step approach.

### Component
At the root of the solution lies the `NgxMobileLayoutComponent` component. We **strongly** advise setting this component as the root of your application in the `app.html`. 

This component has a `main`, `header`, `footer`, `nav`, `flyout`-div and a `content`-div with a `router-outlet`. The items within this component have the following classes:


| Class                 |                                                   |
| --------------------- | ------------------------------------------------- |
| ngx-mobile-layout-main         | A class set to the `main` tag.       |
| ngx-mobile-layout-header         | A class set to the `header` tag.       |
| ngx-mobile-layout-navigation         | A class set to the `nav` tag.       |
| ngx-mobile-layout-content         | A class set to the `content` div.       |
| ngx-mobile-layout-flyout         | A class set to the `flyout` div.       |
| ngx-mobile-layout-flyout-in         | A class set to the `flyout` div when it is added to the DOM.       |
| ngx-mobile-layout-flyout-out         | A class set to the `flyout` div when it is about to be removed from the DOM.       |
| ngx-mobile-layout-aside         | A class set to the aside.       |
| ngx-mobile-layout-aside-in         | A class set to the aside when it is added to the DOM.       |
| ngx-mobile-layout-aside-out         | A class set to the aside when it is about to be removed from the DOM.       |

### Configuration

Once the component is set, we can setup a default configuration for which components need to be rendered in each aforementioned tag. We **strongly** recommend providing this configuration in the `app.config.ts`.

Below is an example of a configuration. Every item within the configuration is optional.

```ts
export const appConfig: ApplicationConfig = {
	providers: [
		provideBrowserGlobalErrorListeners(),
		provideZoneChangeDetection({ eventCoalescing: true }),
		provideRouter(appRoutes),
		provideNgxMobileLayoutConfiguration({
			layout: {
				header: {
					main: MainHeaderComponent,
					right: RightHeaderComponent,
					left: LeftHeaderComponent,
				},
				navigation: NavigationComponent,
				footer: FooterComponent,
				aside: AsideComponent,
				flyout: FlyoutComponent,
      }
		}),
	],
};
```

Any component can be provided to these individual items. The header consists of three possible slots, as is classically the case for mobile headers.

## Guard

Once the configuration is set, these components will be rendered in their corresponding slots, independent of the router. This ensures that we do not have to worry about these components and can focus on rendering the application as is throughout the rest of its life-time.

That being said, at certain points throughout the application we want to override these components by other setups. For instance, on one page we might not want to show a component in the right slot of the header. We can do this by using the `NgxMobileLayoutGuard`.

In the example below we set a new footer component by providing the `DetailFooterComponent`, and remove the component in the right slot of the header by explicitly setting it to null.

To ensure that we go back to the default configuration after routing away from this route, we provide the `NgxMobileLayoutDefaultGuard`.

```ts
	{
				path: 'page2',
				component: Page2Component,
				canActivate: [NgxMobileLayoutGuard],
				canDeActivate: [NgxMobileLayoutDefaultGuard],
				data: {
					mobileLayout: {
						header: {
							right: null,
						},
						footer: DetailFooterComponent
					},
				},
			},
```

### Service

Behind the scenes, the aforementioned guards use the `NgxMobileLayoutService` which is used to set the components in the corresponding slots. This service can be used to adjust the layout at any given time.

In order to use the flyout, there is an `openFlyout` and a `closeFlyout` method. These methods allow you to set a component in the flyout, and will ensure that the correct animation classes are set. If no component is provided, it will default to the default configurated one.

In a similar vain, there's an `openAside` and a `closeAside` method.

***

## Table

Starting off with a simple example, the `ngx-table` works with two primary inputs, the columns and the data inputs.

The columns input expects an array of strings which will represent each column in the table. The keys in this array usually match with properties in the interface of the data you provide to the table, but they do not have to. You can add additional columns that use the entire data object by simply adding keys that are not part of the interface.

The data input provides an array of data that needs to be visualized in the table. Each entry within the array will be represented as a row in the table.

Because of the default templates provided by the table, the above example will render without issues. The table will render the column names as is, so 'name' and 'firstName', and will render the cells as is as well. However, in reality, we want to be able to provide our own templates to each column. We can do this by using the ngx-table-cell.

Each cell can be connected to a column in the columns array by providing the corresponding key to the column input. From here on out, we can overwrite each part of the column by using the headerTmpl, the cellTmpl or footerTmpl templates. Each template is optional and if not provided will default to the default representation.

Using these templates, we can set our own headers and use the property from the data object to render our cells. But, sometimes we don't need a single property or have columns that don't match with any property in the data objects.

In the cellTmpl template we have several props at our disposal to work with. The implicitly provided prop will try to match the column key with a property in the data object. By grabbing the row property, you can use the entire data object. On top of that the index of the row can be used by using the index property.

The ngx-table package comes with two extra cells that are used in common use-cases, being the ngx-date-table-cell and the ngx-currency-cell. These special cells were made to represent date and currency based data; but are optional. For more information about making your own custom cells, see the topic Custom Cells.

***

## Accordion

The `ngx-accordion` provides a easy to use WCAG/ARIA compliant implementation for an accordion. Its implementation exists of a `NgxAccordionComponent` and a `NgxAccordionItemComponent` component. Both can be imported simultaneously by importing `NgxAccordion`.

### Implementation

Using the `NgxAccordionComponent` as a container for our accordion items (`NgxAccordionItemComponent`), we are able to provide correct keyboard navigation for end users. Therefore it is important to always warp your items in the container component.

We use content projection to pass the header and the content of each accordion item, by using the `headerTmpl` and `contentTmpl` ng-templates. Both templates allow for fetching the open state of the accordion, by using the $implicit outlet context.

### Extra configuration

The `NgxAccordionComponent` allows for opening a set of accordion items from the start. This is useful for when you want to open the first item, or specific items in the accordion. By using the `open` property you can either open all items, the first item, a specific item or a set of specific items by passing `all`, `first`, the index of an item or an array of indexes respectively.

An individual `NgxAccordionItemComponent` can also be disabled by providing the `disabled` property. Once disabled, an item's open or closed state cannot be altered by the user. To allow an item to be open from the start and not closeable by the end-user, the `open` property of the `NgxAccordionComponent` will ignore the disabled state of the individual items.

### Styling

The accordion implementation provides several classes we can use to target elements in the accordion. Internally the `NgxAccordionItemComponent` uses the `details` HTML element.

| Class                 |                                                   |
| --------------------- | ------------------------------------------------- |
| ngx-accordion         | A class set to the `NgxAccordionComponent`.       |
| ngx-accordion-item    | A class set to the `NgxAccordionItemComponent`.   |
| ngx-accordion-content | A class set to the content of the accordion item. |
| ngx-accordion-header  | A class set to the header of the accordion item.  |
| is-open  | A class set to the header and the content of the accordion item in case the accordion is open.  |

***

## Configurable layout

The `configurable layout` provides the ability to render components in a grid depending on a provided two dimensional array of keys and corresponding items with a provided template. The combination exists of an `ngx-configurable-layout` and an `ngx-configurable-layout-item`.

### Setup

By using content projection, we render our components inside of a `ngx-configurable-layout-item`. Each item requires a `key` as an input, which will be used to match the provided component with the two dimensional array we provide to the `ngx-configurable-layout` component.

This means that the order of rendering is now no longer depended on how you provide the components in the template, but by the two dimensional array provided to the `ngx-configurable-layout` component. This significantly streamlines the process and allows you to easily refactor existing flows. In the chapters below we'll explain how to provide the two dimensional array to the component.

In order to provide an accessible experience for end-users, the earlier mentioned `NgxDragAndDropService` needs to be provided.

### Accessibility

Currently, default texts have been provided for the following languages: Dutch (`nl`), English (`en`), French (`fr`), German (`de`), Spanish (`es`),Portuguese (`pt`), Turkish (`tr`), and Kurdish (`ku`).

In order to further customize the messages for end users with assistive technologies, we can pass several configuration items to the `ngx-configurable-layout` and `ngx-configurable-layout-item`.

By passing an `itemLabel` and a `rowLabel` we can define specific names for the rows and the items within the rows of the `ngx-configurable-layout`. By default, these are `item` and `list`; but you can change these to your own preference.

The `ngx-configurable-layout-item` also has an optional `label` property which can be used to overwrite both the default and the layout defined label for the item.

### Static

Earlier we mentioned that the layout is build up using a provided two dimensional array. Depending on whether you want this layout to be `static` or `editable`, we provide the array in a different fashion.

When making a `static` layout, the layout itself can not be readjusted on the spot by the end user. A good use-case for this could be a dashboard that comes with a predefined set of layouts the user can pick from.

When the `layoutType` of the `ngx-configurable-layout` is set to `static`, the two dimensional array needs to provided through a `keys` input. This input takes a two dimensional array of key strings that match the ones presented in the template.

### Editable

Unlike with the `static` layout, the `editable` layout allows the user to readjust on the spot by the end user. This means that the end user can toggle items and ,when enabled, reorder these items through drag and drop. A use-case that fits this approach is a fully configurable dashboard, where an end user can pick and choose which items they wish to see.

When setting the `layoutType` to `editable`, the two dimensional array is provided by attaching a `FormControl` to the `ngx-configurable-layout`. Unlike with the `keys` input, the control expects an object with a `key` and an `isActive` property. The latter will be used to let the end user toggle items within the view.

As long as the `showInactive` property is set to false, the inactive items will not be shown in the view. By setting it to true, the inactive items become visible, including a toggle that gets attached to all the items in the view. This toggle allows the items in the view be toggled on and off.

If you for some reason do not wish to make an item in the list toggable, you can set individual items in the control as disabled. You can do this by simply setting the `disabled` property of the item in the two dimensional array to true. This will prevent the toggle from being shown and the corresponding item will receive the class `ngx-layout-item-disabled`.

By default, the toggle is represented by a default html checkbox in the top right corner of the item. This checkbox has the `ngx-layout-item-toggle` class. This toggle however can be overwritten by using the custom `checkboxTmpl` template.

### Drag and drop

`ngx-configurable-layout` provides drag and drop through the Angular CDK implementation. By default, the drag and drop functionality is disabled, and can be enabled through `allowDragAndDrop`.

By default, the package uses the demo styling provided by the Angular CDK team. This can be overwritten by custom styling, using the classes provided in the section `Styling`.

When `allowDragAndDrop` is enabled, we can pass a `dropPredicate`. This function is bound to the layout component and will allow you to determine whether dropping an element in a specific spot is allowed by returning true or false. For more information on the predicate, we refer to the CDK Drag and Drop documentation.

### Item size

To determine how much space an item takes up in the grid, we use the `itemSize` input.

By using the option `fill`, which is the default option, the components will be sized to maximize filling up the grid.

By using the option `fit-content`, the size of the components themselves will define how much space they take up.

By using the option `equal`, all items in the entire grid will take up an equal amount of space. This also applies to the height of the elements, but this will require you to set the height of your items to `height:100%` for this to take effect.

### Gaps

In order to create spacing between items in the layout, `ngx-configurable-layout` provides two inputs, `columnGap` and `rowGap`.

Both properties expect a CSS based amount (in px, rem, %, etc.) and are both optional. This is the preferred way of adding spacing between your items, as using margins can sometimes create unexpected results due to the CSS Grid based implementation.

### Styling

By default, `ngx-configurable-layout` always provides minimal styling. Several classes are provided to further style the grid as needed.

| Class                          |                                                                             |
| ------------------------------ | --------------------------------------------------------------------------- |
| ngx-layout-grid                | The overarching grid container used by the `ngx-configurable-layout`        |
| ngx-layout-row                 | A row in the `ngx-configurable-layout`                                      |
| ngx-layout-item                | A cell in the `ngx-configurable-layout`                                     |
| ngx-layout-drag-placeholder    | A class to style the custom placeholder used when drag and drop is enabled. |
| ngx-layout-item-toggle         | A class to style the default checkbox used in `editable` layouts.           |
| ngx-layout-item-inactive       | A class to style the inactive items used in `editable` layouts.             |
| ngx-layout-item-disabled       | A class to style the disabled items used in `editable` layouts.             |
| ngx-layout-grid-inactive-shown | A class given to the container when the inactive items are being shown.     |

***

## Image marker

The `ngx-image-marker` components provides the ability to visualize and add annotations to an image by using both the [MarkerJs2 and the MarkerLive packages ](https://markerjs.com/).

**Important:** Due to the nature of the package and ZoneJS, some of the features from MarkerJs2 are overwritten with an Angular approach, as they currently do not work with ZoneJS.

### Setup

To setup the `ngx-image-marker`, we simply need to provide an image url to `image` and a description of the image to the `imageDescription` input of the component. From there on out, we can add and visualize annotations to the provided image.

We can switch between edit mode and view mode by using the `canEdit` Input. Simultaneously we can add starter data by providing `startState`.

The `stateUpdated` Output will emit whenever a change has been made to the annotations during edit mode, whilst `markerClicked` will emit whenever a marker is clicked during view mode.

By providing both the `zoomLevels` and the `currentZoomLevel` we can adjust how much you can zoom in on to the image, and at which zoom level you wish the image to be.

Additionally, we can pass a set of `markerTypes` we want the MarkerJs package to be restricted to. It's important to know that we need to provide markers for both the view and the edit mode, given they both use different packages and interfaces; being `marker-live` and `markerjs2` respectively.

### Styling

By default, `ngx-image-marker` always provides minimal styling from the marker packages. These classes have been set by the `ngx-image-marker` component and match with the corresponding classes of the marker package.

We refer to the [styling settings documentation](https://markerjs.com/reference/interfaces/istylesettings.html) for more information regarding these classes.

| Class                                  |                                         |
| -------------------------------------- | --------------------------------------- |
| ngx-image-marker-notes-area            | notesAreaStyleClassName                 |
| ngx-image-marker-toolbar               | toolbarStyleColorsClassName             |
| ngx-image-marker-toolbox               | toolboxStyleColorsClassName             |
| ngx-image-marker-toolbar-button        | toolbarButtonStyleColorsClassName       |
| ngx-image-marker-toolbar-button-active | toolbarActiveButtonStyleColorsClassName |
| ngx-image-marker-toolbox-button        | toolboxButtonStyleColorsClassName       |
| ngx-image-marker-toolbox-button-active | toolboxActiveButtonStyleColorsClassName |

### Accessibility

Currently, both the [MarkerJs2 and the MarkerLive packages ](https://markerjs.com/) do not allow for keyboard interaction. Because of that, it is important to correctly inform users about the WCAG/WAI-ARIA implications.

Efforts are being made to improve the WCAG/WAI-ARIA compliance of the package, but no deadline has been set at the time of writing.

***

## Display content
The `*\displayContent` directive provides the ability to hide parts of the template based on a loading, error and/or offline status and optionally replace those by default components provided in the application.

### Setup

In order for the directive to function correctly, some base configuration has to be provided. For each status, we can provide a fallback component we wish to render when each of these statuses are true. These components should implement the `NgxDisplayContentComponent` abstract.

Each component is optional and can be overwritten by a custom template where the directive is used.

```ts
providers: [
	provideNgxDisplayContentConfiguration({
		components: {
			loading: DisplayContentLoadingComponent,
			error: DisplayContentErrorComponent,
			offline: DisplayContentOfflineComponent,
		},
	}),
];
```

Due to the fact that these components are optional, we might provide a loading state to the directive and not have a loading component to show. By default, the directive will then render the initial template. To override this behavior the configuration allows a property `hideWhenNoTemplateProvided` to be set to true, which will hide the initial template instead.

By default, we need to provide the offline condition to the directive ourself in order to display the offline fallback. Because this status, unlike the error and the loading status, is based on a single input; we've provided the ability to automatically listen to the the online status of the application, using the `NgxOnlineService` provided in this package. Setting `listenToOnlineStatus` to true will automatically handle the offline status.

```ts
providers: [
	provideNgxDisplayContentConfiguration({
		hideWhenNoTemplateProvided: true,
		listenToOnlineStatus: true,
		components: {
			loading: DisplayContentLoadingComponent,
			error: DisplayContentErrorComponent,
			offline: DisplayContentOfflineComponent,
		},
	}),
];
```

### Implementation

Once the initial configuration is provided, we can use the `*\displayContent` directive. This directive is a structural directive and requires an object with the status as an input. The directive has 3 potential statuses to listen to, being `offline`, `loading` and `error`. These statuses are checked in the earlier mentioned order.

As an example, if the application is offline and we automatically listen to the online status, the offline fallback will be shown first; even if the loading status is currently set to true. Once the application is back online, then the loading fallback will be shown. Only then, if the loading status is false, will a potential error fallback be shown based on the error condition.

```html
<!-- This will not render the provided div, but the provided loading fallback instead -->
<div *displayContent="{loading: true}">Hello! This content will be rendered when</div>

<!-- This will render the provided div -->
<div *displayContent="{loading: false}">Hello! This content will be rendered when</div>
```

### Override configuration

In certain cases we wish to override the default components we've provided or we wish to provide extra information to the default components. We can use this by providing additional configuration to the `*\displayContent` directive.

Each implementation of the `NgxDisplayContentComponent` comes with a any-typed data Input. We can pass this data to the component by providing this in the configuration object.

```html
<!-- This will not render the provided div, but the provided error fallback including the provided data-->
<div *displayContent="{error: true}; condition: {error: {data: 'This is the error'}}">
	Hello! This content will be rendered when
</div>
```

Sometimes, we do not wish to use the default component at all, and want to provide a custom template instead. We can also do this by providing a template in the override configuration.

```html
<ng-template #errorTmpl> This is our custom error template! </ng-template>

<!-- This will not render the provided div nor the provided fallback component, but will render the errorTmpl above.-->
<div *displayContent="{error: true}; condition: {error: {template: errorTmpl}}">
	Hello! This content will be rendered when
</div>
```

### Accessibility

In order to provide a WCAG/ARIA compliant implementation, the `*\displayContent` directive automatically sets the `aria-live` and `aria-busy` labels when needed.

By default, the `aria-live` label gets set to `polite`. You can overwrite this setting using the `ariaLive` property in the override configuration.

```html
<div *displayContent="{loading: true}; ariaLive:'assertive' ">Hello world!</div>
```

***

## NgxOnlineService

`ngx-layout` provides a root service `NgxOnlineService` that offers a SSR friendly approach to the online status of the application. Listening to the `online$` Observable will provide you with a simple true or false based on the current status.