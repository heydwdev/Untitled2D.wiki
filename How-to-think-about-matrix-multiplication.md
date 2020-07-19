# Introduction
When I was first taught matrix multiplication, I was given a series of formulas to practice, so I could manually calculate the result of multiplying matrices with vectors or other matrices. The intuition behind matrix multiplication, what it actually meant, was skipped over as if understanding what was actually going on wasn't important. Take the rows, multiply by the columns and sum up.

So for a long time I was very confused, matrix multiplication was just some numbers arranged in a grid which you'd apply some strange process to. I hope in this article, by thinking about vectors and how to move them around, that we can reveal a deeper understanding what matrix multiplication actually means in the hope that someone learning matrix multiplication and linear algebra for the first time won't have to be as confused for as long as I was.

# Vectors and Forces
Before we discuss matrices and matrix multiplication, we need to talk about vectors.

Vectors are a useful concept because they can describe both the direction and an amount of something. This is very useful when writing equations of motion, as this neatly captures how forces act on an object.

Starting with Newton's second law of motion, the law states that the "sum of the forces _F_ on an object is equal to the mass _m_ of that object multiplied by the acceleration _a_ of the object": 

![f1]

What you may not have realised, if you unfamiliar with physics, is that both _F_ and _a_ are actually vectors. We can make the equation much more explicit by adjusting the notation. I'll also express the equation in terms of _a_, since it is often more useful to think about how an object accelerates.

![f2] 

Notice how _a_ and _F_ have gained a little arrow symbol above them to denote that they are vectors. The summation is included to really make explicit that there can be more than one force.

Hopefully you can visualise, that in order for an object to move, there needs to be a dominant force acting in a particular direction. Forces often compete against each other, for example gravity vs nominal force or movement vs friction, in a metaphorical tug of war. When a force 'wins', i.e. is greater than its opposing force, this causes an object to accelerate in the direction of that force.

# Vector addition 

Hopefully vector addition has a nice intuition, if vectors point in the same direction then their quantities will combine. If the vectors point in opposite directions they will subtract. And if one vector points right, and a second points up, the result will point to the right and up.

# Pondering vector multiplication...

So I want us to stop for a minute and imagine that we are mathematicians living some time ago and that we just invented the vector. Having played around with vector addition for a while, we then consider what it might mean to multiply two vectors together.

Also, since vectors can be represented by a point, let's just think about points. If this seems strange, it's intentional, but stick with it.

In the graph above there are 3 points, _O_, _B_ and _X_. Take a moment to think about what should happen to _X_ when _X_ is multiplied by _B_, by _O_ and then by some point between _O_ and _B_.

Since _B_ is on the point [1, 1], you might argue that argue that since _B_ is all 1's and multiplying a value by 1 doesn't change the value, then _X_ should stay at _X_ when multiplied by _B_.

_O_ is on the point [0, 0]. Since this is all zeros, and multiplying a value by 0 makes it 0, then _X_ should move to point _O_ when multiplied by _O_.

Now for the third point between _O_ and _B_. Given the reasoning above, if we multiply _X_ by _B_ and move _B_ towards _O_, then we should assume that _X_ gets closer to _O_ as _B_ moves towards _O_.

# Thinking about rotations

So we've decided that multiplying _X_ by some point along the line _O_ -> _B_ would move _X_ towards _O_. And by further reasoning if _B_ were to move towards _X_, then _X_ would move away from _O_. So multiplication along this line, should scale _X_.

By what if, rather than moving _B_ along the line, we rotated it? What would happen to _X_? Well, it would seem reasonable that _X_ should rotate proportionally to the rotation at _B_.

Great, so we've just invented a load of stuff. What does any of this mean? Where are we going?

Go back to thinking about _B_ at [1,1], which we've said shouldn't move _X_ - it's the do nothing operator. The question then becomes what operation, that takes the point [1,1] and when multiplied by _X_, doesn't cause _X_ to change? 

This is where stuff might get confusing, so take it slow.

 * Break down into 2 vectors.
 * Can multiply the x parts and y parts, giving the same answer
 * But for rotations we want to relate to theta
 * Trig defines cos(theta) and sin(theta)
 * Generate a second vector perpendicular
 * This is our do nothing [1,1]
 * when theta > 0, basis vectors move 

# Thinking about rotations in terms of basis vectors

# Clarifying the difference between points and transforms

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=F=ma
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\vec{a}=(\sum_{n=0}^{N}\vec{F_n}})/m