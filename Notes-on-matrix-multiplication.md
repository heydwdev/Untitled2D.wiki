# Introduction
Matrices describe transformations. Although if your education was anything like mine, you might assume that matrices and matrix multiplication is actually about applying strange procedures to a grid of numbers: take a row, multiply by a column, sum up and repeat. The intuition behind matrix multiplication, what it actually meant, was never explained. 

I hope in this article I can explain what is actually going on when we multiple something by a matrix. We'll begin by thinking about what transformations look like when applied to vectors. Then we'll thinking about rotations. Finally we'll dive into the rotation matrix as an example that should bring several concepts together. 

By the end of this article you'll hopefully have a good intuition and a deeper understanding of why matrix multiplication is how it is.

# Thinking about transformations

So I want us to stop for a minute and imagine that we are mathematicians living some time ago and that we just invented the vector. 

In the graph above there are 3 points, _O_, _B_ and _X_. _O_ and _B_ represent a transformation. _X_ is a vector. Take a moment to think about what should happen to _X_ when _X_ is multiplied by _B_, by _O_ and then by some point between _O_ and _B_. Don't worry about the maths for now.

Since _B_ is on the point [1, 1], you might argue that argue that since _B_ is all 1's and multiplying a value by 1 doesn't change the value, then _X_ should stay at _X_ when multiplied by _B_.

_O_ is on the point [0, 0]. Since this is all zeros, and multiplying a value by 0 makes it 0, then _X_ should move to point _O_ when multiplied by _O_.

Now for the third point between _O_ and _B_. Given the reasoning above, if we multiply _X_ by _B_ and move _B_ towards _O_, then we should assume that _X_ gets closer to _O_ as _B_ moves towards _O_.

# Thinking about rotations

So we've decided that multiplying _X_ by some point along the line _O_ -> _B_ would move _X_ towards _O_. And by further reasoning if _B_ were to move towards _X_, then _X_ would move away from _O_. So multiplication along this line, should scale _X_.

By what if, rather than moving _B_ along the line, we rotated it? What would happen to _X_? Well, it would seem reasonable that _X_ should rotate proportionally to the rotation at _B_.

Great, so we've just invented a load of stuff. What does any of this mean? Where are we going?

A good question would be to ask, why does the transformation, represented at [1,1] leave _X_ where it is? Once we have the answer to the 'do nothing' problem, we then want to use the same understand and reasoning to construct a function that will rotate points. When our function has input 0 (no rotation) it should yield the 'do nothing' transform.

If we can do both those things then we'd probably have a pretty good understanding of matrix multiplication.


 * Break down into 2 vectors.
 * Can multiply the x parts and y parts, giving the same answer
 * But for rotations we want to relate to theta
 * Trig defines cos(theta) and sin(theta)
 * Generate a second vector perpendicular
 * This is our do nothing [1,1]
 * when theta > 0, basis vectors move 

# Thinking about rotations in terms of basis vectors

# Clarifying the difference between points and transforms
