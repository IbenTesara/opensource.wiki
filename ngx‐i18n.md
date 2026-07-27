# Introduction
`@ibenvandeveire/ngx-i18n` is a lazy-loaded modular approach to i18n.

By splitting up translations in multiple individual files, we have the ability to further separate concerns between features and are able to load translations in a lazy loaded way.

At its core, the package works with `TranslationLoaders` that define which files need to be loaded in and `TranslationLoaderGuards` to know when a `TranslationLoader` needs to load in specific files. When files are shared, the loader will always use the already loaded in file, reducing loading times even further.

# Installation
```shell
npm install @ibenvandeveire/ngx-i18n
```

# Versioning

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

# Contents
## NgxI18nRootService and NgxI18nService

As `@ibenvandeveire/ngx-i18n` works with a modular approach, each feature has its own instance of the `NgxI18nService` which contains its own set of translations. When working within a feature and requiring a translation from the translation service, always use this service.

However, the package also has a root service, `NgxI18nRootService`. Because whilst each feature will handle and load its own translations when needed, the application needs one single source of truth to which language is being used. This root service serves as this source of truth, and will also save the current language to the localStorage.

Both services extend `NgxI18nAbstractService<Language>`, an abstract base class exposing the `currentLanguage` getter method.

## Setup

### Concept

The `ngx-i18n` package allows for multiple translation files to be loaded in for each individual feature. Because of that, we often refer to `translation paths` in the documentation.

These paths are simply a path to a JSON file with translations, ending with a slash.

### Root
When setting up the `ngx-i18n` package, we start by providing the necessary configuration in the root of the application. We strongly advice to do this in the `app.config.ts`.

```ts
providers:[
 ...
		provideNgxI18nConfiguration({
			defaultAssetPaths: ['./i18n/core/'],
			availableLanguages: ['en'],
			defaultLanguage: 'en',
		}),
 ...
]
```

In the above example, we set a few necessary configuration items. We set the default language, the languages available to the application and we add an array of all paths we default to when no paths are provided to the translation loaders.

On top of these properties there are also two extra optional parameters we can pass, being `languageRouteParam` and `cacheBust`. The `languageRouteParam` is the parameter used in the route to fill the language in, which defaults to `language`. The `cacheBust` parameter allows for caching to be busted when needed.

### Feature
Once the configuration is provided on the root level, we can now configure translations for individual routes and their children. In the example below we provide the necessary translation paths for the individual route.

```ts
export const TestRoutes: Routes = [
	provideWithTranslations(
		{
			path: '',
			component: TestComponent,
		},
		['./i18n/test/', './i18n/shared/']
	),
];
```

## NgxI18nSetLanguageGuard and NgxI18nGuard

In many applications we want the language parameter to be part of the routing. To do so, `@ibenvandeveire/ngx-i18n` provides two guards, the `NgxI18nSetLanguageGuard` and the `NgxI18nGuard`.

On one hand, the `NgxI18nSetLanguageGuard` can be set on the base route of the application to automatically set the current language of the application to the route. If there was previously a current language selected, the language will be fetched from the localStorage and will be used. If not, the provided default language will be used.

The `NgxI18nGuard` will both ensure that, once the language is set, the correct translations are loaded and will prevent users from altering the url and setting a language that is not available. When linked to a language that is not provided as an available language, this guard will default the language back to the default language.

In some setups, the base route of the application does not have a component and currently redirects to a fixed language. In order to circumvent this issue, `@ibenvandeveire/ngx-i18n` also provides a dummy component `NgxI18nEmptyComponent` that can be used instead.

```ts
{
    path: '',
    canActivate: [NgxI18nSetLanguageGuard],
    component: NgxI18nEmptyComponent,
},
{
    path: ':language',
    canActivate: [NgxI18nGuard],
    loadChildren: () => import('../feature/feature.routes').then((m) => m.FeatureRoutes),
},
```

***

## Translation loader

When using `provideWithTranslations`, the `NgxI18nTranslationLoaderGuard` is automatically added to the route. This guard resolves all translation files for the provided paths before the route is activated.

Behind the scenes, the guard uses the `NgxI18nMultiTranslationHttpLoader`, which loads multiple JSON files in parallel and merges them into a single translation object. Already loaded files are reused, so shared translation paths are only fetched once.

### NgxI18nLoadingService

The `NgxI18nLoadingService` exposes loading state while translation files are being fetched. This can be used to show a loading indicator during language switches or initial load.

### Custom client

When translations are not served as static JSON files, you can provide a custom client by passing a `client` type to `provideNgxI18nConfiguration`. The client must extend `NgxI18nAbstractClient` and implement the method to fetch translations for a given language and path.

```ts
provideNgxI18nConfiguration({
	defaultAssetPaths: ['./i18n/core/'],
	availableLanguages: ['en'],
	defaultLanguage: 'en',
	client: CustomI18nClient,
}),
```

***

## Mocks

For testing purposes, `@ibenvandeveire/ngx-i18n` provides mocks for the i18n services.

| Mock | Description |
| ---- | ----------- |
| `NgxI18nRootServiceMock` | A mock implementation of the `NgxI18nRootService` |
| `NgxI18nServiceMock` | A mock implementation of the `NgxI18nService` |

```ts
import { NgxI18nRootServiceMock } from '@ibenvandeveire/ngx-i18n';

providers: [
	NgxI18nRootServiceMock(jest.fn(), 'en'),
],
```

