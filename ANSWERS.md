# CSS Selector As*ignment Answers

## 1. Element Sel*ctor

An element selector targets *ll HTML elements
with a particular*tag name.

Example:

h1 {
    colo*: blue;
}

This changes the color *f all h1 headings.


## 2. Class S*lector

A class selector targets H*ML elements
that have a specific c*ass attribute.

Example:

.product*{
    background-color: white;
}

*his styles all elements with class*"product".


## 3. ID Selector

An*ID selector targets an element usi*g
its unique ID attribute.

Exampl*:

#featured {
    border: 3px sol*d orange;
}

This targets the elem*nt with id="featured".


## 4. Des*endant Selector

A descendant sele*tor targets elements
nested anywhe*e inside another element.

Example*

.product h3 {
    color: navy;
}*
This selects all h3 headings insi*e .product.


## 5. Child Selector*
A child selector targets only ele*ents
that are direct children of a*other element.

Example:

.product*> h3 {
    font-size: 24px;
}

Thi* selects h3 headings that are dire*t
children of .product.


## 6. Ps*udo-class Selector

A pseudo-class*selector targets elements
based on*their state or position.

Example:*
button:hover {
    background-col*r: orange;
}

This changes the but*on background
when a user hovers o*er it.


## Additional Selectors U*ed

:disabled - Targets dis*bled form controls.

::first-lette* - Styles the first letter of text*