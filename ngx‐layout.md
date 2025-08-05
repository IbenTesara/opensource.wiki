## Introduction
In an ever more complex world, modern day applications need to visualize complex datasets in a way that is both easy to understand and easy to interact with. The `ngx-layout` package aims to provide an answer to both common and more complex use-cases, enhancing both the user and the developer experience!

Designed to adapt to your individual needs, this layout package comes with little to no styling up front. Using this approach, there are less restrictions for developers to adjust the styling to your visual identity.

## Installation

Install the package first:

```shell
npm install @studiohyperdrive/ngx-layout
```

## Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Follows the Angular major version
- `minor`: Introduces new features and (potential) breaking changes
- `patch`: Introduces bugfixes and minor non-breaking changes

## Contents

### Table

### Accordion

The `ngx-accordion` provides a easy to use WCAG/ARIA compliant implementation for an accordion. Its implementation exists of a `NgxAccordionComponent` and a `NgxAccordionItemComponent` component. Both can be imported simultaneously by importing `NgxAccordion`.

#### Implementation

Using the `NgxAccordionComponent` as a container for our accordion items (`NgxAccordionItemComponent`), we are able to provide correct keyboard navigation for end users. Therefore it is important to always warp your items in the container component.

We use content projection to pass the header and the content of each accordion item, by using the `headerTmpl` and `contentTmpl` ng-templates. Both templates allow for fetching the open state of the accordion, by using the $implicit outlet context.

#### Extra configuration

The `NgxAccordionComponent` allows for opening a set of accordion items from the start. This is useful for when you want to open the first item, or specific items in the accordion. By using the `open` property you can either open all items, the first item, a specific item or a set of specific items by passing `all`, `first`, the index of an item or an array of indexes respectively.

An individual `NgxAccordionItemComponent` can also be disabled by providing the `disabled` property. Once disabled, an item's open or closed state cannot be altered by the user. To allow an item to be open from the start and not closeable by the end-user, the `open` property of the `NgxAccordionComponent` will ignore the disabled state of the individual items.

#### Styling

The accordion implementation provides several classes we can use to target elements in the accordion. Internally the `NgxAccordionItemComponent` uses the `details` HTML element.

| Class                 |                                                   |
| --------------------- | ------------------------------------------------- |
| ngx-accordion         | A class set to the `NgxAccordionComponent`.       |
| ngx-accordion-item    | A class set to the `NgxAccordionItemComponent`.   |
| ngx-accordion-content | A class set to the content of the accordion item. |
| ngx-accordion-header  | A class set to the header of the accordion item.  |
| is-open  | A class set to the header and the content of the accordion item in case the accordion is open.  |

### Ngx-Configurable-Layout

### Ngx-Image-Marker
