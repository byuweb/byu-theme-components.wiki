## Introduction 

We have a certain format for how we have our scss files structured. We detail below how these files interact with one another and where you should make changes when you do so.

## What is SCSS?

CSS stylesheets are getting larger, more complex, and harder to maintain. This is where a preprocessor can help. SCSS, or Sassy CSS, lets you use features that don't exist in CSS yet like variables, nesting, mixins, inheritance and more. Variables can allow you to easily re-use colors without remembering their hexadecimal values. Mixins can help you re-use the same CSS attributes in multiple places without manually duplicating the code. 

Once you use a pre-processor, SCSS files will be translated into CSS files that your website can use.

![](https://theme-dev.byu.edu/sites/theme.byu.edu/files/scss-to-css.png)

## How do our files interact?
Within each component directory are several .scss files. For example, let's look at byu-footer. It has:

* byu-footer.scss - this is where we put our selectors and reference mixins for the component.
* byu-footer-common.scss - this is where we have all our mixins. All the styling that is shared between the other files is entered here. If you are tweaking existing styling, you will find the actual css defined in mixins here.
* byu-footer-extras.scss - While byu-footer.scss is bundled into the internal component styling (included in the js file for components), this file is compiled into the single byu-theme-components.css file (essentially) which applies as normal css after the web component styling. This is used to provide flash-of-unstyled content fixes (or FOUC - to show styling for the split second the component is loading on the page). This file also includes css overrides that we need to ensure the styling is correct. Sometimes styling for the component is overridden by other css on the person's website, and this file helps ensure important styling is not overridden. 

![](https://theme-dev.byu.edu/sites/theme.byu.edu/files/mixins-infographic.png)
![](https://theme-dev.byu.edu/sites/theme.byu.edu/files/mixins-example.png)

## How does all this scss get compiled?
[insert how this gets compiled - byu-footer.scss into the js file, byu-footer-extras into the css file]