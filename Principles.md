* Treat pure functions as a baseline. Function should have an input and output, it shouldn't touch global objects unless very explicitely stated.
* Do not put pure functions into class.
* In fact, do not use class at all; we should move beyond that.
* Advanced logic like view dimensions calculations, events sorting and overlap etc. should be pure functions in their own modules. It should not be coupled with components.
* Business logic and external API calls should be contained and in their own modules too.
* Avoid DOM manipulation, even if it is the virtual DOM. Let the component be rerendered.
* It is better to have more uncoupled, generic components rather than few specific, tightely coupled components.
* Components can be nested and accessed as [children prop](https://facebook.github.io/react/tips/children-props-type.html). Use it to reduce coupling.