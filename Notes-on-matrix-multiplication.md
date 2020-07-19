# Introduction
Matrices describe transformations. Although if your education was anything like mine, you might think that matrices and matrix multiplication is only about applying strange procedures to a grid of numbers: take a row, multiply by a column, sum up and repeat. The intuition behind matrix multiplication, what it actually meant, was never explained. 

# Thinking about transformations

As I said at the start, matrices describe transformations. If you were to picture some graph paper, a transformation would move the corners of each square. Since this is linear algebra, all points will remain parallel and evenly spaced, and the origin remains at the origin after a transformation.

Transformations can be represented as a point, so lets think about how the graph paper will be effected, as we choose different transformations.

It is easiest to try and visualize the transformations that occur on the line between the origin [0,0] and [1,1]. The transformation represented at [1, 1] leaves everything in place, nothing changes. As we move away from [1,1] and towards [0,0] the grid would start to shrink. When we reach [0,0] all points would have collapse onto the origin. 

We can then get more creative and choose other positions for the transformations. We can rotate [1,1] which will cause all points to rotate, we can choose the other quadrants, which will cause flipping, or we can choose a point where the x position is greater than the y position causing some kind of squishy / stretchyness.

So that's what a transformation looks like, now what about the maths?

# Thinking about the maths 

A good place to start, is to think about why the transformation represented at [1,1], leave all points where they are? What is it actually representing? 

The point [1,1] is actually describing 2 vectors, one pointing to [1,0] and the other at [0,1]. 


 * Break down into 2 vectors.
 * Can multiply the x parts and y parts, giving the same answer
 * But for rotations we want to relate to theta
 * Trig defines cos(theta) and sin(theta)
 * Generate a second vector perpendicular
 * This is our do nothing [1,1]
 * when theta > 0, basis vectors move 

# Thinking about rotations in terms of basis vectors

# Clarifying the difference between points and transforms
