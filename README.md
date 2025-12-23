Accordion custom element
===

This repository explores if and how custom elements could be used to implement an accordion component reproducing a subset of the features of the GOV.UK Accordion component.

> [!WARNING]
> Code is **not** production ready and just aimed at probing the boundaries of custom elements,
> understanding where they'll help but also where they may make things more convoluted

Custom elements are a native feature of browsers and we may benefit from using them for our own components.
Particularly, it may save us from implementing the code looking up for `[data-module="<MODULE_NAME>"]` elements across the DOM and letting the browser take care of finding the elements to initialise.

The accordion offers a relatively complex component to implement, which allows to probe the limits of custom elements.
Particularly, it'll let us explore splitting the component into two sub components and how web components handle the situation:
 - a `govuk-accordion-section` component responsible for enhancing an individual section of the accordion and toggling its visibility when clicking the heading
 - a `govuk-accordion` component responsible for toggling the visibility of all the different sections it contains 

## How to use this repository

Besides the code of this project, this repository documents each step of the build in thorough commit messages.

If you want to run the project, no build required, serve the root of the repository using your favourite tool, for example:

- With Node.JS: `npx serve` or `npx browser-sync start -s . --no-ui --watch .`
- With Python: `python3 -m http.server`
- With PHP: `php -S localhost:8000`

## Scope

The repository will limit itself to:
- exploring the use of [custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements), not other web components technologies (like [templates & slots](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_templates_and_slots) or [the shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM)). These could be explored in future works (particularly template and slots to create complex HTML client side).
- using autonomous custom elements (ie. `<custom-element>` tags) and not customized built-in elements (ie. `<element is="custom-element">`) as [Safari will not be implementing customized built-in elements](https://github.com/WebKit/standards-positions/issues/97) and an alternative is being explored in the form of [custom attributes](https://github.com/WICG/webcomponents/issues/1029) (quite excited about that one 😁).
- reproducing feature of the accordion tied to custom elements and component initialisation, not reproducing all the features of the GOV.UK Accordion

## Overall plan

- [x] Create an HTML page with the target markup
- [ ] Implement the `govuk-accordion-section` component
    - [ ] Enhance the initial markup
    - [ ] Prevent double initialisation
    - [ ] Listen to clicks and toggle content visibility
    - [ ] Add an `open` property
    - [ ] Add an `open` attribute to initialise open
    - [ ] React to changes of the `open` attribute
    - [ ] Simulate GOV.UK Frontend's check for support
- [ ] Implement the `govuk-accordion` component
    - [ ] Enhance the initial markup
    - [ ] Handle click on the button to toggle the sections
    - [ ] React to sections getting toggled individually using `CustomEvents` from the `govuk-accordion-section`
        - [ ] Dispatch event from the `govuk-accordion-section` component
        - [ ] React to events in the `govuk-accordion` component
- [ ] Reproduce `initAll` and `createAll` functions
- [ ] Implement passing `i18n` messages from the `govuk-accordion` to the `govuk-accordion-section`
- [ ] Implement receiving configuration in `govuk-accordion`

## Decision points

For a production implementation, we'll need to resolve the following decisions:

- how to markup the internals of an element when no semantics are attached? `<div class="...">` or `<custom-tag-name>`?
    
