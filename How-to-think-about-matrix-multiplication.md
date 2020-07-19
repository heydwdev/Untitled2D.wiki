# Introduction
When I was first taught matrix multiplication, I was given a series of formulas to practice, so I could manually calculate the result of 2x2 and 3x3 matrices. The intuition behind matrix multiplication, what it actually means, was skipped over as if understanding what was actually going on wasn't important.

For a long time I found the act of performing matrix multiplication very confusing. For example, I didn't really understand how taking a vector and multiplying it by a rotation matrix actually worked.

I hope this page will include all the little bits of understanding, that give matrix multiplication actual meaning, in the hope that someone learning matrix multiplication and linear algebra for the first time won't have to be as confused for as long as I was.

# Vectors and Forces
Before we discuss matrices and matrix multiplication, we need to talk about vectors.

Vectors are a useful concept because they can describe both the direction and an amount of something. This is very useful when writing equations of motion, as this neatly captures how forces act on an object.

Starting with Newton's second law of motion, the law states that the "sum of the forces _F_ on an object is equal to the mass _m_ of that object multiplied by the acceleration _a_ of the object": 

![f1]

What you may not have realised, if you unfamiliar with physics, is that both _F_ and _a_ are actually vectors. We can make the equation much more explicit by adjusting the notation. I'll also express the equation in terms of _a_, since it is often more useful to think about how an object accelerates.

![f2] 

Notice how _a_ and _F_ have gained a little arrow symbol above them to denote that they are vectors. The summation is included to really make explicit that there can be more than one force.

Hopefully you can visualise, that in order for an object to move, there needs to be a dominant force acting in a particular direction. Forces often compete against each other, for example gravity vs nominal force, movement vs friction in a metaphorical tug of war. When a force 'wins', i.e. is greater than its opposing force, this causes an object to accelerate in the direction of that force.

# Vector addition 

# What does vector multiplication mean?

# Deciding the rules of vector multiplication

# Thinking about rotations

# Thinking about rotations in terms of basis vectors

# Clarifying the difference between points and transforms

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=F=ma
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\vec{a}=(\sum_{n=0}^{N}\vec{F_n}})/m