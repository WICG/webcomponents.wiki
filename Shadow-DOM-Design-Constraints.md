## Simple Component

**internal DOM tree**

* implementation details are not accessible using standard DOM traversal/query APIs: [`Node`](https://dom.spec.whatwg.org/#node), [`ParentNode`](https://dom.spec.whatwg.org/#parentnode), [`Element`](https://dom.spec.whatwg.org/#element), etc.)
* when traversing implementation details, you can't easily walk out.
* [Event target](https://dom.spec.whatwg.org/#dom-event-target) values do not leak implementation details.
* [Active element](https://html.spec.whatwg.org/multipage/interaction.html#dom-document-activeelement) values do not leak implementation details.
* you can style implementation details with CSS
* document selectors do not match inside of the implementation details
* if `<style>` element works inside of the implementation details, selectors in that style element do not match outside of the implementation details.

## Nested Components

* The outside of implementation details is not always main document. Sometimes it's the implementation details of another component.

## Inherited Components

* 

## Component With One Insertion Point

* 





