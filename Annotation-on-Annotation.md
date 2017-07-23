Annotation-on-annotation: This features allows a user to create an annotation which, instead of being simply associated with a canvas, can instead be associated with another annotation.  For example, an annotation may be a comment which the creating user wants to associate with a translation anntotation, which in turn might be associated with a canvas.

Ultimately there must be the "first" or head annotation which is associated with a canvas.

- this in effect creates a linked list, and necessitates a recursive search for the head of the list (the first one which actually points to a canvas, which any anno must ultimately do)
- this recursive search must be used:
    - at creation, to determine the canvas in order to construct the required-list id
    - at getAnnosViaCanvas; forget 