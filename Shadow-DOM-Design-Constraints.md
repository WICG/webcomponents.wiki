## Simple Component

Example:

* implementation details are not accessible using standard DOM traversal/query APIs: [`Node`](https://dom.spec.whatwg.org/#node), [`ParentNode`](https://dom.spec.whatwg.org/#parentnode), [`Element`](https://dom.spec.whatwg.org/#element), etc.)
* when traversing implementation details, you can't easily walk out.
* [Event target](https://dom.spec.whatwg.org/#dom-event-target) values do not leak implementation details.
* [Active element](https://html.spec.whatwg.org/multipage/interaction.html#dom-document-activeelement) values do not leak implementation details.
* you can style implementation details with CSS
* document selectors do not match inside of the implementation details
* if `<style>` element works inside of the implementation details, selectors in that style element do not match outside of the implementation details.

## Inherited Components

Example:

* 

## Component With One Insertion Point

Example: 

* Need to let internal implementation details style children, distributed in to the insertion point.

## Component With Several Insertion Points

Example:

* Need a way to select which children go into which insertion point.

## Nested Components

Example: [my-editing-bar + my-zebra](https://gist.github.com/dglazkov/e8402f9ab18ad7ef2e7d)

* The outside of implementation details is not always main document. Sometimes it's the implementation details of another component.
* Another component's insertion point may end up being a child of the component.

## 



