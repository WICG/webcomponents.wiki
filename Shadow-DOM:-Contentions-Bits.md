## Multiple Shadow Roots per Element

### Current state: 
* removal being discussed

### Discussion:
[Aug 2011](http://w3-org.9356.n7.nabble.com/Component-Model-Shadow-DOM-Subtree-per-element-One-or-Many-td45247.html), [Feb 2014](https://readable-email.org/list/public-webapps/topic/shadow-tree-style-isolation-primitive#content-67)

### Summary:
Pros:
* enables consistent story for adding shadow trees to builtins
* provides reasoning about subclassing DOM trees

Cons:
* complexity: (link to trac.webkit.org patch removing the code?)
* performance: subclassing DOM trees can result in "submerged" trees that aren't rendered but still participate in style/layout

### Cost/benefit of change:
* Disables the use case for general inheritance-based component composition (examples: http://blog.quickui.org/2013/11/08/filling-slots-in-shadow/)
* Makes implementing Shadow DOM easier

### Alternative ideas:
* add imperative equivalent, the ability to transfer a shadow tree from one host to another.

## The default value of "closed shadow tree" flag

Current state:

Discussion:

## The imperative distribution API