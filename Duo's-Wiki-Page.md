#About Angular 2
**Angular 2** is a framework for building client applications in HTML and either JavaScript or a language (like Dart or TypeScript) that compiles to JavaScript.

##Cross Platform

###Progressive web apps

Use modern web platform capabilities to deliver app-like experiences. High performance, offline, and zero-step installation.

###Native

Build native mobile apps with strategies from Ionic Framework, NativeScript, and React Native.

###Desktop

Create desktop-installed apps across Mac, Windows, and Linux using the same Angular methods you've learned for the web plus the ability to access native OS APIs.

##Speed and Performance

###Code generation

Angular turns your templates into code that's highly optimized for today's JavaScript virtual machines, giving you all the benefits of hand-written code with the productivity of a framework.

###Universal

Serve the first view of your application on node.js, .NET, PHP, and other servers for near-instant rendering in just HTML and CSS. Also paves the way for sites that optimize for SEO.

###Code splitting

Angular apps load quickly with the new Component Router, which delivers automatic code-splitting so users only load code required to render the view they request.

##Productivity

###Templates

Quickly create UI views with simple and powerful template syntax.

###Angular CLI

Command line tools: start building fast, add components and tests, then instantly deploy.

###IDEs

Get intelligent code completion, instant errors, and other feedback in popular editors and IDEs.

##Full Development Story

###Testing

With Karma for unit tests, you can know if you've broken things every time you save. And Protractor makes your scenario tests run faster and in a stable manner.

###Animation

Create high-performance, complex choreographies and animation timelines with very little code through Angular's intuitive API.

###Accessibility

Create accessible applications with ARIA-enabled components, developer guides, and built-in a11y test infrastructure.

#Architecture
The framework consists of several libraries, some of them core and some optional.

You write Angular applications by composing HTML _templates_ with Angularized markup, writing _component_ classes to manage those templates, adding application logic in _services_, and boxing components and services in _modules_.

Then you launch the app by _bootstrapping_ the _root module_. Angular takes over, presenting your application content in a browser and responding to user interactions according to the instructions you've provided.

Of course, there is more to it than this. You'll learn the details in the pages that follow. For now, focus on the big picture.

![](https://angular.io/resources/images/devguide/architecture/overview2.png)

The architecture diagram identifies the eight main building blocks of an Angular 2 application:
* Modules
* Components
* Templates
* Metadata
* Data binding
* Directives
* Services
* Dependency injection

Source: [Angular 2 Official Documentation](https://angular.io/docs/ts/latest/guide/)