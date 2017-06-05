# Contribute

> If you want something done, do it yourself; otherwise it'll never get done.
>
> -- Alicia Figgs

Contribution is one of the key principles behind the success of this repository. Together we can all make better code and that includes you too.

If you find a bug you need fixed or a feature you'd like to add, you have the power to get it done.

## How to Contribute

1. You will need a github account: https://github.com/

2. You will need to have the following installed on your computer:

    - git - [Git Installation Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
    - NodeJS - [NodeJS Download Page](https://nodejs.org/en/download/)

3. Fork this repository. [Guide to Forking a Repository](https://guides.github.com/activities/forking/)

5. Serve the components locally in your web browser. From the terminal and the root directory of the repository: `npm run serve`

    - This will allow you to develop and see your changes in real time.
    - You can run multiple browsers simultaneously and have their views in sync.

4. [Make your changes](#how-to-make-changes).

6. Test your changes locally in as many browsers as possible. Make sure that you check that your changes didn't break other things.

7. Create a pull request: https://guides.github.com/activities/forking/#making-a-pull-request

8. Once your pull request has been approved you have the option to delete your fork. Do not delete the fork until the pull request has been approved.

## How to Make Changes

All changes need to meet the following guidelines.

- Web Components must act as much like native elements as possible.

    - If your component uses HTML attributes then you must observe the attribute for changes using [attributeChangedCallback and observedAttributes](https://developers.google.com/web/fundamentals/getting-started/primers/customelements#reactions).

    - Your component must define property [setters and getters](https://developers.google.com/web/fundamentals/getting-started/primers/customelements#jsapi) where appropriate.

- Web components should degrade gracefully. Do you best to provide 100% functionality even when files fail to load or browsers do not support features.

### Learn About Web Components

You need to understand the concepts behind web components. Read these well:

- https://developers.google.com/web/fundamentals/getting-started/primers/shadowdom
- https://developers.google.com/web/fundamentals/getting-started/primers/customelements

After understanding those pages there are a few more things that you need to learn to build web components. Currently some of the major web browsers do not yet have full support of web components. To combat this problem we've implemented [polyfills](https://en.wikipedia.org/wiki/Polyfill), but because we're using the [Shady CSS polyfill](https://github.com/webcomponents/shadycss) you'll want to [refer to our CSS guide](https://github.com/byuweb/byu-theme-components/wiki/Modifying-the-CSS).

### File System Structure

The `/components` directory contains all of the web components that make up the byu-theme-components. There is a directory for each component and that directory contains all of the resources needed for that component. This includes:

- The main `html` file
- [CSS Files](https://github.com/byuweb/byu-theme-components/wiki/Modifying-the-CSS)
- [JavaScript Files](#)

