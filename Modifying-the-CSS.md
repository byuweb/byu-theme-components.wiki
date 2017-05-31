## Introduction 

We have a certain structure for how we have our scss files structured. We detail below how these files interact with one another and where you should make changes when you do so.

## What is SCSS?

[insert explanation here from somewhere online]

## How do our files interact?
Within each component directory are several .scss files. For example, let's look at byu-footer. It has:

* byu-footer.scss - this is where we put our selectors and reference mixins for the component.
* byu-footer-common.scss - this is where we have all our mixins. All the styling that is shared between the other files is entered here. If you are tweaking existing styling, you will find the actual css defined in mixins here.
* byu-footer-extras.scss - While byu-footer.scss is bundled into the internal component styling (included in the js file for components), this file is compiled into the single byu-theme-components.css file (essentially) which applies as normal css after the web component styling. This is used to provide flash-of-unstyled content fixes (to show styling for the split second the component is loading on the page). This file also includes css overrides that we need to ensure the styling is correct. Sometimes styling for the component is overridden by other css on the person's website, and this file helps ensure important styling is not overridden. 

[insert image showing how the two files reference the byu-footer-common.scss]

## How does all this scss get compiled?
[insert how this gets compiled - byu-footer.scss into the js file, byu-footer-extras into the css file]