EDIT: Actually, ignore everything below. I've just gone back and noticed there's a [body.vertices property](http://brm.io/matter-js/docs/classes/Body.html#property_vertices) which should be able to give us what we need. Untested as of yet.

# problem

I've just tried tons of different ways to retrieve the vectors that make up a `fromVertices` body once it has been created. The goal is to find a way for offspring to inherit some combination of the parents' vectors.

None of them work in an extremely straightforward fashion. I'm using this page to keep track of my efforts to crack this.

The key to this not working easily is that bodies are created *at* their current location using the vectors/vertices supplied. Once they are created, the original vectors/vertices data is lost as soon as it moves. It'll either be a matter of storing this information somewhere else too, or manipulating the data we can retrieve to get the vectors that define the shape. 

```
body.axes    Vector[]
An array of unique axis vectors (edge normals) used for collision detection. These are automatically calculated from the given convex hull (vertices array) in Body.create. They are constantly updated by Body.update during the simulation.
```
This only returns vectors that are normal to the edges of a body. These change as the body moves and do *not* dictate the bodies' original construction vectors. It's possible we can de-normalise these and calculate vertices from these points, agnostic of the origin, but I would need to sit and think about how. 

```
body.bounds    Bounds
A Bounds object that defines the AABB region for the body. It is automatically calculated from the given convex hull (vertices array) in Body.create and constantly updated by Body.update during simulation.
```
This only returns a Bounds object used to resolve collisions for the body in *that* frame. This constantly changes and does *not* dictate the bodies' original construction vectors. It's possible we can use this to calculate vertices, but I would need to sit and think about how. I'm not sure how Matter's Bound object works. 

```
body.parts    Body[]
An array of bodies that make up this body. The first body in the array must always be a self reference to the current body instance. All bodies in the parts array together form a single rigid compound body. Parts are allowed to overlap, have gaps or holes or even form concave bodies. Parts themselves should never be added to a World, only the parent body should be. Use Body.setParts when setting parts to ensure correct updates of all properties.
```
I really thought this would work but actually it's for returning the bodies that make up a body. Unless we drastically change our approach, and define cells using sub-bodies, then inherit from those sub-bodies, this won't work.

# solution

I think the best way to do this would be to manually store the vertices/vectors as a property of the `Cell` at the same time as creating a cell, in addition to passing the vertcies/vectors to the `Matter.Bodies.fromVertices(x, y, [[vector]], [options], [flagInternal=false], [removeCollinear=0.01], [minimumArea=10])` method. This is clumsy, and I can't really guarantee we'll be able to do it, but I'm up for trying. 

Once we're happy we've got the vectors stored in the cell, we can look at ways to combine two parents' bodies when creating offspring (ew). We run the risk of getting into some [pretty complex geometry](https://stackoverflow.com/questions/2667748/how-do-i-combine-complex-polygons) here so I suggest we proceed with caution.