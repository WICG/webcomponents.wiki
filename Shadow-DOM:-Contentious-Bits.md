## A. Multiple Shadow Roots per Element

Current state: **removal being discussed**

Spec Bug: [Consider removal of multiple shadow roots](https://www.w3.org/Bugs/Public/show_bug.cgi?id=28446)

Discussion:
[Aug 2011](http://w3-org.9356.n7.nabble.com/Component-Model-Shadow-DOM-Subtree-per-element-One-or-Many-td45247.html),
[Feb 2015](https://readable-email.org/list/public-webapps/topic/shadow-tree-style-isolation-primitive#content-67)

Pros:
* enables consistent story for adding shadow trees to builtins
* provides reasoning about subclassing DOM trees

Cons:
* complexity: (link to trac.webkit.org patch removing the code?)
* performance: may result in "submerged" trees that aren't rendered but still participate in style/layout

Cost/benefit of change:
* Disables the use case for general [inheritance-based component composition](https://github.com/w3c/webcomponents/wiki/Shadow-DOM-Design-Constraints-In-Examples#inherited-components)  and Firefox UI in XBL)
* Makes implementing Shadow DOM easier

Alternative ideas:
* add imperative equivalent, the ability to transfer a shadow tree from one host to another.
* [Ryosuke/Ted/Jan Proposal](https://github.com/w3c/webcomponents/wiki/Proposal-for-changes-to-manage-Shadow-DOM-content-distribution)

## B. The default value of "closed shadow tree" flag

Current state: **in need of consensus**, currently spec'd as _open-by-default_, with strong opposition to flip to _closed-by-default_.

Spec bug: [The default value of open/closed flag](https://www.w3.org/Bugs/Public/show_bug.cgi?id=28445)

Discussion:
[June 2011](https://lists.w3.org/Archives/Public/public-webapps/2011AprJun/thread.html#msg1364),
[Feb 2012](https://lists.w3.org/Archives/Public/public-webapps/2013JanMar/thread.html#msg535),
[Oct 2012](https://lists.w3.org/Archives/Public/public-webapps/2012OctDec/thread.html#msg312),
[Mar 2013](https://lists.w3.org/Archives/Public/public-webapps/2013JanMar/thread.html#msg800),
[Feb 2014](https://lists.w3.org/Archives/Public/www-style/2014Feb/thread.html#msg221),
[Feb 2014](https://lists.w3.org/Archives/Public/www-style/2014Feb/thread.html#msg294),
[Feb 2015](https://readable-email.org/list/public-webapps/topic/shadow-tree-style-isolation-primitive#content-67)

Open-by-default Pros:
* offers enough of a doorstep to avoid unintentional wandering across composition boundaries.
* compatible with most of today's tooling/testing/introspection techniques in the wild

Open-by-default Cons:
* developers are likely to ignore the doorstep in cases where they "just need stuff done", and thus negatively affect component's composition qualities (robustness, maintainability, reuse).

Closed-by-default Pros:
* provides a more explicit barrier to prevent deliberate access (though not actively hostile attempts at gaining entry)
* ensures that the internal structure of the component is never part of the contract between component user and component developer

Closed-by-default Cons:
* forces component testing to use different code from what is shipping (no way to test the inside of the component instance)
* disables a class of introspection tooling (example: [design-mode introspection in a drag/drop designer](https://polymer-designer.appspot.com/)) and checkers (example: [accessibility checker](https://github.com/GoogleChrome/accessibility-developer-tools))
* breaks event delegation

Alternative Ideas:
* Don't have the default value. Make developer choose their mode when creating a shadow root.

Feedback from Web Developers:
* [1](https://www.w3.org/Bugs/Public/show_bug.cgi?id=27775#c11)

## C. The imperative distribution API

Current state: **needs working proposal**

Spec bug: [Specify imperative API for node distribution](https://www.w3.org/Bugs/Public/show_bug.cgi?id=18429)

Discussion:
[Spec bug](https://www.w3.org/Bugs/Public/show_bug.cgi?id=18429),
[Feb 2014](https://lists.w3.org/Archives/Public/public-webapps/2014JanMar/thread.html#msg376),
[Apr 2014](https://gist.github.com/dglazkov/ce96f673b0b2ce7b8c55)

Pros:
* Enables more flexible ways to select content into insertion points.
* Imperative API that explains the declarative ```<content>``` element's magic is good for the platform.

Cons:
* There are several [proposals](https://gist.github.com/dglazkov/ce96f673b0b2ce7b8c55#distribution-callback), each with its own weaknesses, with no clear winner.

Alternative Ideas:
* There are several possible [workarounds](http://jsbin.com/baholi/3/edit?html,js,output), but they do not satisfy the [web components gold standard](https://github.com/webcomponents/gold-standard/wiki#content)'s [content reprojection](https://github.com/webcomponents/gold-standard/wiki/Content-Reprojection) criteria.

## D. Separate Event Retargeting from of Style Composition

Current state: **being considered**

Spec bug: [Make event retargeting optional](https://www.w3.org/Bugs/Public/show_bug.cgi?id=28444)

Discussion:

Pros:
* Smaller primitives make implementation easier

Cons:
* Event retargeting is still necessary for closed shadow trees.

## E. Shadow boundary-piercing combinators

Current state: **being considered for removal**

Discussion: [Sep 2013](https://lists.w3.org/Archives/Public/public-webapps/2013JulSep/thread.html#msg454),
[Feb 2014](https://lists.w3.org/Archives/Public/www-style/2014Feb/thread.html#msg32),
[Jan 2015](https://lists.w3.org/Archives/Public/www-style/2014Jan/0603.html)

Pros:
* Provides somewhat mechanical workaround for existing CSS theming frameworks
* Empowers widget consumers to tweak pre-developed widgets
* Provides UA stylesheet equivalent.

Cons:
* Third-party theming anti-pattern
* Developers are tempted to put everything into their "UA stylesheet equivalent"
* Contributes negatively to potential performance opportunities.

Research:
* [Shadow-piercing Combinators in the Wild](Shadow-piercing-Combinators-in-the-Wild)