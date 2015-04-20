This is a quick summary of the design decisions made while specifying and implementing [Shadow DOM](w3c.github.io/webcomponents/spec/shadow/), as well as insight gained from implementation experience.

## Objective

Shadow DOM is a core primitive of [Web Components](Why-Web-Components%3F), responsible for hiding implementation details of a component in the same way the HTML elements hide theirs.

### Concept

* **internal DOM tree** -- a way to use DOM an CSS inside of the element ([`basic-calendar-month`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#calendar))
* **insertion points** -- some way to position element's children inside of the internal DOM tree ([`basic-carousel`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#basic-carousel))

### Transitive properties 
Things that fell out of exercising the concept.

* **multiple shadow trees per host** -- to provide override/reuse internal trees when using inheritance ([`basic-sequence`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#basic-sequence))
* **distributions** -- because another element's insertion point may end up being your child ([example](https://gist.github.com/dglazkov/e8402f9ab18ad7ef2e7d))
* **event retargeting** -- because events reveal your guts ([`basic-calendar-month`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#calendar))
 * we must go deeper, `relatedEvent` retargeting ([`basic-calendar-month`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#calendar))
 * deeper still, intersection of distributions and event retargeting (example)
* **`activeElement` retargeting** -- because focus can point to your guts ([`basic-calendar-month`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#calendar))
* **style scoping** -- because want to style things only in internal DOM tree ([`basic-calendar-month`](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#calendar))


### Closing the Gaps 
Things that were added as a response to real-life scenarios.
* **`::content` pseudo-element** -- because components commonly want to style elements, distributed insertion points (example)
* **shadow-piercing combinators** -- because of legacy code, global styling needs, and tweaking ([examples in the wild](https://github.com/w3c/webcomponents/wiki/Shadow-piercing-Combinators-in-the-Wild#not-unreasonable-use-cases))
* **open and open-by-default shadow root** -- because testing/introspection/tweaking tools need access ([accessibility checker](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#accessibility-checker))
