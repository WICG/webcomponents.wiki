The objective of Web Components is to help alleviate the **Composition Problem**, which is a part of the larger [Multiple-Actor Problem](https://gist.github.com/dglazkov/fee1dcb9690baf73dff0).

Desired results:
* fewer breakages when changing out middleware or UI parts of the web app, or when adding third-party components
* thriving, open ecosystem of [mix-and-match components](http://www.w3.org/2008/webapps/wiki/Component_Model_Use_Cases#Widget_Mix-and-Match) from various vendors

**Idea**: let's make it easier to build components that are truly reusable across frameworks.

**Problem**: it is impossible to make all frameworks, future and past, arrive at and agree on a common contract. 

**Proposed Solution**: Since every framework (aside from canvas/rendering ones) relies on DOM, in order to be reusable, your components **should be indistinguishable from HTML/DOM elements**.

### Core Primitives

* **Custom Elements**: a component is an HTML element.
* **Shadow DOM**: hide implementation details of an element (nee component) in the same way the HTML elements hide theirs.
