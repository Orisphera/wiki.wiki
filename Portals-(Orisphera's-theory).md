_Orisphera is not a physicist, so everything in this article is just speculations._

_This page contains views Orisphera used to hold on this topic, some of which are contrary to what Orisphera thinks now. Some changes appeared after the decision of deprecation of OW (although the notes weren't added until way later) and may be published in future publications._

**Portals** are hypothetical physical objects studied by [[Orisphera]]. The name was picked randomly. It may have been influenced by the computer game series _Portal_ if WYG is not the only thing from there that Orisphera used to know but forgot, but the evidence for that is very weak.

Orisphera's idea was to imagine space that can only curve in the form of portals and physics in it.

There is an implementation of portals, two WIP implementations, and some planned implementations. The already made and WIP implementations only have 2 dimensions of space.

An interesting result is that in 2-dimensional space, the number of portals is always even provided that the outside geometry is perfectly normal.

# Definitions
Portals are conic singularities with the $720^\circ$ angle. What that means will be explained below. By combining portals, you can make something that acts like a singularity with other angles. Orisphera has read an article stating that conic singularities are not as interesting as black hole singularities but thinks that the former are interesting, too.

A portal has 2 fewer dimensions than the space it is in. In 3-dimensional space (or (3+1)-dimensional spacetime), they are like 1-[branes](https://en.wikipedia.org/wiki/Branes), or strings. In 2-dimensional space (or (2+1)-dimensional spacetime), they are like 0-branes, or point particles.

When you go around a portal, you don't get to the point where you started. However, if you go around it twice, you get to the starting point. This may sound like the [plate trick](https://en.wikipedia.com/wiki/Plate_trick), but Orisphera doesn't view these as the same.

In (3+1)D spacetime and higher, they can recombine if going around them in a way that should become going around some empty space gets you to the original point. They can also pass through each other under a similar condition, but Orisphera hasn't come up with a construct where that is possible, but recombination isn't.

A diagram showing a cut surface in the default starting position in 2D with labels is temporarily unavailable.

To think of portals or simulate them, another type of objects can be used. Orisphera calls them cut surfaces (previously untitled surfaces). They are based on a way to think of [compactification](en.wikipedia.org/wiki/Compactification (physics)). Note that, unlike portals, cut surfaces cannot be detected. A cut surface has two locations that must have the same shape. (This requirement will be discussed in more details later.) When something goes through a cut surface, it appears to instantly teleport (note that that's neither classical teleportation nor quantum teleportation) to the other one. It may look like the sides of a cut surface are at the same place and the locations are at different places, but in fact, in order to get from one of sides of a location to the other one, you have to go around it, but the corresponding parts of sides of the locations of the same cut surface are the same points. Portals are the edges of cut surfaces.

Note that in the picture, cut surfaces are shown as straight lines. However, they can be in any other shape without affecting anything. A more correct way of drawing them would probably be as oscillating like strings and even creating closed loops.

You can think that closed cut surfaces are useless because a space with them is equivalent to a space without them and with the parts inside them swapped. In this case, that's true, but it can be not in some cases when the cut surface passes through another one.

The default starting position is as follows:

In 2D space, the locations of the cut surface are opposite sides of a rectangle, and the portal locations are its vertices; locations of the same portal are placed at the ends of a side that is not a location of the cut surface. This way, the points on the surface locations that are the limit points of an interval perpendicular to the cut surface are, in fact, the same point, and if something goes through the cut surface from the inside of the rectangle, it stays inside and vice versa.

In 3D space, the locations of the cut surface are the bases of a right circular cylinder, and the points on them correspond is such a way that the limit points of each cylinder's element as an interval are, in fact, the same point. This way, if something goes through the cut surface from the inside of the cylinder, it stays inside and vice versa.

# Compactification
In the default starting position, one dimension between the locations of the cut surface is compactified. You can use more of them to compactify the other dimensions.

In 2D space, one can do the following:

- Bring both locations of another portal into the space with one dimension compactified;
- Push it through the cut surface;
- Pull it back.

This way, the cut surface can recombine with itself. With WSSR, this makes the portals change the way they can move. (Unlike in an example below (see Super-free portals), Orisphera couldn't find an intermediate state with more degrees of freedom.) After that, there will be an area where both spatial dimensions are compactified, and one can only get there from a remote location.

In 3D space, one can make a portal put into the space with a dimension compactified recombine with itself to get two portals there that act like portals in 2D space. Then, they can compactify the remaining two dimensions. Finally, they can pull the portals one can go between to get to the area with all the dimensions compactified back out as one portal. This creates an area with all 3 dimensions compactified that can only be accessed from a remote location, like above.

Note that in the latter case, one can't pull the portals used to compactify the second dimension back out. The condition for recombination is only satisfied for one of the two possible starting locations.

The above ways compactify the space as a torus. It may seem impossible to compactify it as a sphere because that requires the space to be curved. However, there is a way to do so by only curving space in 3 conical singularities, one of which has the angle $180^\circ$ while the other two have the angle $90^\circ$ each. In the case of portals, they would actually consist of two portals each, and by going between. them, you can escape the "compactified" area.

# Super-free portals
In 2D space, if you rotate one of the locations of the cut surface by $180^\circ$, something interesting happens. The locations of the cut surface touch and stick to each other in a single point. After that, you can move the portals to any points as long as you don't make the segments connecting locations of the same portal each parallel. In advanced terms, the system now has 8 degrees of freedom, like a system of 4 point particles has.

Note that whether you feel that depends on how you hold them. Let's say your assistant holds the ends of one of locations of the original cut surface, and you hold one of the ends of the other one normally and the other one passing your arm between the locations of the cut surface and pull it out. In this case, you will sense the increased freedom. However, if you start holding them normally and don't take your hands off of the portals to switch to a more comfortable (after you rotate it) pose, you won't - unless your assistant also holds their portals like that.

In the above paragraph, I assumed that you don't feel your assistant's hands holding the same portals as you do. One way this is possible is if the space is, in fact, 3D (and the spacetime is (3+1)D), but one dimension is compactified in the area where the portals are, and the portals are hidden within rigid cylinders with parts that can rotate relative to each other. You and your assistant should hold on different heights in this case.

# Generalised cut surfaces
Super-free portals show that portals and cut surfaces passing through each other are not the only possible "joints" of cut surfaces. There is another one, where the parts of the cut surface location (you can consider them as the same cut surface or different ones) go along 4 rays coming from the same point and reversing the order of the 4 parts they divide the space into. A problem with this "4-joint" is that you can neither move it in your mind nor require that they can't be in the same place, so you have to have an infinite amount of possible "joints".

One way to solve this problem may be by introducing something Orisphera calls generalised cut surfaces. They can have an arbitrary amount of locations, and you can cycle through them. Which way you go in that loop depends on which direction you go through it. However, Orisphera doesn't know if they can solve this problem.

Another way to solve this problem is by having the strong same-shape requirement (see below), rendering the "4-joint" useless.

# Strong same-shape requirement
Originally, Orisphera assumed that, while the spatial shape of the locations of a portal or cut surface has to be the same, the shape in spacetime doesn't. In other words, they assumed the locations could move differently. The requirement that they can't is what Orisphera calls the strong same-shape requirement.

Without this requirement, the following question appears: if one location of a cut surface stays in place while the other spins or accelerates, what will happen to a body that goes through it? The original Orisphera's answer was that it would gradually start spinning or accelerating, respectively, before reaching the cut surface, then this starting becomes stopping when the object passes through the cut surface, and then it will gradually stop spinning/accelerating. This means that the cut surface would create a force similar to the inertia forces, which is probably a case of gravity.

With this requirement, some things that were possible without it become harder or impossible. You can't make super-free portals from the default starting position, and if you get them in a different way, they won't be that free. If you want to move one location of a cut surface relative to the other one, you will have to use other portals. You also can't lift one location of a cut surface off a table by pushing through the other one.

However, it also allows you to make something impossible without it. Let's say that you hide the locations of a cut surface in the default starting position in two plates. In this case, it will be impossible to move them relative to each other (bring them closer together or farther away from each other or slide one of them) without using other portals. Orisphera remembers reading a fantasy or sci-fi book where there were objects like that, but can't find it. By using a more advanced setup, you can make something that can move relative to something else as it wants to, like in [CFMOT](https://contest-for-millions-of-thousands.fandom.com/wiki/CFMOT) and [Chris Hallbeck](https://youtube.fandom.com/wiki/Chris_Hallbeck)'s art or, if you use other portals, infinitely. That's what Orisphera thought at first, but then they realised that, in order to handle rotation correctly, more advanced setups including other portals are needed for all of these. Orisphera soon came up with one, though didn't publish it for a long time because they did other things, and when they return to edit this article, they didn't remember to do so.

Orisphera now thinks that the strong same-shape requirement makes more sense than what they originally used. However, if you allow the spacetime to be curved not only in the form of portals, it is more like without the strong same-shape requirement; moreover, you can make the locations of a portal appear to have different shapes. In this case, the locations will still have the same shape, like the spacecraft with a [warp drive](https://en.wikipedia.org/Warp_drive) is stationary within its "bubble."

# Compactificationless versions
Orisphera has come up with a restriction that disallows compactification. In this version, each point has a corresponding point in a Euclidean space, and the properties (lengths of paths) must be the same for the actual space and the Euclidean space, but different points in the former can map to the same point in the latter. So, we can have several sheets (which we can define as numbers) so that each point is defined by the point in the Euclidean space and the sheet it's on; in this case, cut surfaces switch the sheet. It seems like these versions are only possible with strong same-shape requirement.

Interestingly, SSSR and compactificationless versions have similar history. SSSR appeared in the plans for a game ([[Ortal (video game)|Ortal]]) long before officially appearing, and in the later plans for Minetest: Ortal, a future modification of a game engine called Minetest, the original way to create portals resulted in a compactificationless theory, also long before they officially appeared.

# The Flattening
Orisphera has found an interesting case of portal recombination: if you reduce the size of a compactified dimension to null, the portal will dissipate into tiny pieces, and the space with the compactified dimension will become infinite. When they re-visited it (way) after having realised there is the strong same-shape requirement as a possibility that makes more sense than the version they originally thought of, they realised that with it:

* Reducing the dimension size can't be stopped, so anything in there will be flattened with as great force as needed (like normal reaction from the Earth or other object considered infinitely heavy) and probably flow away;
* For the same reason, they can't figure out what happens when the size surpasses null; it should go on to become negative, but that doesn't seem to make any sense. They have found some solutions, but they are weird.

A way to try to solve this problem is by imagining another cut surface appearing; one of the locations of it separates the locations of the portal, and another one is at a different place. Unfortunately, Orisphera couldn't model this situation by doing so.

Despite the failure above, Orisphera has found a way this could go for the outside part: new space appears that has a dimension compactified with the size equal to the absolute value of the size that the dimension in the old inner part should have by the formula, i.e., 0 at the key moment and increasing linearly at the same rate, and the space after can be described as having one location of a cut surface as the original locations after something like an inelastic collision and the other one in the new space. The question of what the new space is filled with is similar to the question of what happens to information that falls into a black hole, though the answer to the black hole question doesn't seem to fit the collapsed space question. If the part with a compactified dimension was connected to the outside world, the opposite happens to the connection: the outside location of the cut surface connecting them becomes two locations of a cut surface that move away from each other at the same rate. (There are two ways to view that as opposite.)

Another suggested option was that Marker is born.

This situation is impossible in compactificationless versions.

# Portals vs fields
Let's say there are a homogenous (at least far away from our point of interest) electric field and a cut surface in the default starting position perpendicular to the field's force lines far away from it. (We can say that because there are no rotated cut surfaces.) What will the force lines near it be?

One possible solution is that they will be the same. This is what Orisphera calls the **simple solution**. Note that it is not always correct, but in our case, it is.

To define other solutions, let's look at the criteria they must meet. To define them, we first need to know the ways to differentiate fields.

A scalar field (a field that takes numbers as its values rather than vectors) has a vector derivative called gradient. It shows in which direction the field changes and by how much. A vector field has two derivatives: the divergence is a scalar value showing how much force lines start or end in a point, and the curl is a vector (in 3D) field showing how much a field "twists" around the point.

A vector field has null divergence iff it is a curl of some field. A vector field has null curl iff it is a gradient of some field.

The criteria that an electrostatic field must satisfy are that its curl is null and its divergence is the charge density. Normally, the first one means that it is the gradient of a scalar field. That field is the potential field. By requiring it to exist with modified geometry, you get what Orisphera calls the **potential solution**.

When trying to find it algebraically, Orisphera came up with the concept of **quasi-charge** of cut surfaces. It is the charge that makes the same field in space without cut surfaces.

Originally, Orisphera thought it would be the same as the flow of the field through the cut surface. Later, they discovered a setup where it's not. Orisphera called the quasi-charge in this case the induced quasi-charge. To make it, instead of putting it into external field, Orisphera put a charged particle between the locations. In this case, they get positive quasi-charge on the one side and negative quasi-charge on the other one. The same happens with quasi-mass, so the locations should repel if they work this way and there is no strong same-shape requirement. (Here, Orisphera assumes that quasi-charge and quasi-mass work like charge and mass of a normal particle do.)

Orisphera didn't define the rules for what happens in the portal itself. At first, that might not seem like a big deal, but it is, because even a dot changes what is around it if it's charged. As another example, if a magnet falls through the disk of an imaginary circle, it just falls, but if that circle is made out of a superconductor, it can't just fall through.

One way it can evolve is the **superconductor solution**. Note that it's not a solution in exactly the same sense as the simple solution and the potential solution are; they are both possible within the superconductor solution. It states that portals act like superconductors in all fields, i.e., the flow through them can only change by charges passing through them.

Let's say there is a charged particle moving along the compactified dimension. As it moves, its electric field force lines will start pulling it back more and more, and eventually it will stop and change its direction. It will oscillate; Orisphera doesn't know for sure but thinks its amplitude will stay the same.

A problem can be seen if we consider gravity. If we describe it the same way as we describe electric field, even small air flow through it will amplify itself and create strong wind. That means that we need something to counteract this effect.

The potential in this case still can exist, but we would need to add a rule that crossing a cut surface adds a constant that may be different for different cut surfaces. However, it may be possible to devise a solution where we don't, but the flow through a closed surface can't change other than by charges passing through it. Here, the portal becomes like a tiny dipole.

# A closed time-like curve achieved with portals
Turns out portals are enough to travel back in time and even create paradoxes.

Note that not every time-travelling can create paradoxes. Moreover, not every time-travelling to the past can create paradoxes. For example, if we define time as the local time, travelling to the west fast enough will send you back in time, but you cannot go back because you can't go east fast enough. (In the case of Earth, you can travel further to the east and jump one day into the future as you cross the [International Date Line](en.wikipedia.org/wiki/International Date Line). Also, the space is curved. However, that's not important. The same argument can be said about a flat space that isn't "compactified".) In order to make a paradox, you need something called a closed time-like curve. It's a path that, when you take it, takes you to the point in spacetime where you started.

To see how that's possible, we need to use the special relativity theory. It basically states that the spacetime geometry is not what we think it is, and in order to express something in a different reference frame, you have to use a transform different from the one we use normally. The difference only gets apparent at high speeds.

When something goes through a cut surface, it gets to its other location simultaneously with its "disappearance" in the original location. However, simultaneity is relative. If the cut surface was created in a moving spaceship, it makes time travel possible. With another cut surface, you can make a closed time-like loop.

This might seem like an argument against the existence of portals, but scientists consider closed time-like loops a real possibility. The (incorrect) multiverse interpretation of quantum mechanics suggests that a time-traveller may end up in a different universe<ref>i.e., the universes whose amplitudes majorly affected the amplitudes of a group of similar universes through time-travelling can be different</ref>. The solutions that scientists consider are weirder. In one of them, the universe would fix itself. (Orisphera knows ways that could happen in two cases (one way for each). In both cases, the time-traveller happens to be misinformed). In another one, the time-traveller wouldn't even think of creating one. The multiverse solution also implies (or at least seems to imply) that, by going through a cut surface, one ends up in a different universe<ref>in the same sense</ref>. This results (or at least seems to result) in a problem when trying to recombine portals.

These results don't apply to compactificationless versions.

# Variants of portals
Note that these generalisations are **not** what Orisphera calls generalised cut surfaces. Also, they don't exist in compactificationless versions.

## Size-changing portals
The locations of these have different si~~z~~es, and one could make something larger or smaller using them. Quantum mechanics probably wouldn't allow that. However, there's the dilaton field, which Orisphera remembers reading changes the si~~z~~e of objects.

**Note that portals themselves aren't "si~~z~~e-changing" in a detectable sense, but closed paths through the cut surfaces are. The same note applies to other generalisations.**

## Time-travelling portals
The locations of these are shifted in time. They allow for easy closed time-like curves.

## Size-changing time-travelling portals
These are a combination of the above.

## Time-dilating portals
These are a version of time-travelling portals where the time you travel by depends on the time linearly. Going through these changes the rate at which processes happen in a way that one doesn't notice anything.

## Size-changing time-dilating portals
These are a combination of the above.

## Speed-preserving size-changing time-dilating portals
These are a version of the above where the factors by which si~~z~~e and time are changed are the same.

Special relativity seems to disallow other si~~z~~e-changing and time-dilating portals.

## Weak portals
These are not a generalisation. They can be made from normal portals (except for normal size-changing ones that are not just a straight line) by gluing their locations together. In order to get to the original point, one has to go around them and:
* go along them for a particular distance for shifted weak portals;
* time-travel to their previous or next (depending on the direction) period of oscillations for weak time-travelling portals.

If they are size-changing and/or time-dilating, they'll get your size changed and/or time dilated respectively.

Although Orisphera called these weak portals, it's possible to create normal portals from shifted weak portals. One special case of them, which Orisphera calls the $180^\circ$-shift portals, is also a normal portal and can also be made by making a normal portal recombine with itself.

It was mentioned before that there's nothing really "size-changing" or "time-travelling" (or "time-dilating") about portals themselves in any detectable sense. With weak portals, that's not true.

# Pushing one location through the other one
If you push one location of a cut surface through the other one, several things can happen depending on how you do so.

In 2D, this will create super-free portals.

In 3D, it may seem like you can do that by using an ellipse-shaped portal and rotating them in a way that you normally rotate an ellipse-shaped ring to fit it through another one of the same shape and size. However, in this case it will bump into itself. (If you stick them on a plank, the plank will bump into the portal. If you put the location that you push through the other one in a box, the box will bump into its own inside.)

Interestingly, if you do it in a certain way, it will recombine with itself and make a $180^\circ$-shift portal that goes through its own cut surface. You can bring these "ends" together to make a normal one. Note that the recombination is a version of the flattening, so the case where the location we put it through doesn't move is already paradoxical (assuming we have the strong same-shape requirement, which, as stated above, makes more sense than the "weak" version).

Another option is to use si~~z~~e-changing portals. In this case, you can think of the cut surface avoiding this and eventually forming a "bubble" with itself inside. If you remove it and swap the insides, you will have a separate world that is "compactified" in an unusual way.

A similar thing for time-travelling portals creates a world where the time is compactified, i.e., everything there must oscillate with the same period.

No version of this is possible in compactificationless versions.

# Implementation in computer games
Orisphera knows the following implementations of portals (not counting the time dimension; see below for what 2DLL means):

* Ortal (2D, 2DLL) in Python;
* (WIP) Drag'n'Drop Portals (2D, 2DLL) in C++ (currently with an unknown bug resulting in memory corruption when loading);
* (WIP) Paul's Weird Adventure (2D, 2DLL) in JS;
* (Planned) BlenderP (3D, cut surfaces) (if enabled in space settings) (Blender fork);
* (Planned) A voxel game engine (arbitrary number of dimensions, the method may depend);
* (Planned) Autortal, a game where the player can't interact with it after the simulation starts (2D, 2DLL);
* (Planned) A variation of chess (2D, 2DLL).

One wanting to make a computer game with them should note this:

## Storage
Ortal stores the map as a two-dimensional linked list. This can be thought of as putting a one-sided cut surface between every 2 adjacent cells. This option is viable if portals can only go along some grid lines in 3D or be in vertices in 2D or are "thick," i.e., occupying space that includes where they can go in the first case

Another option is to use cut surfaces like Orisphera uses in their mind. This allows for the following:

* It can be used for optimisation.
* It allows for cut surfaces that have one location rotated by an arbitrary angle relative to the other one; note that that's impossible in voxel games.
* It can be used to create games without the strong same-shape requirement.

It's probably already the way compactification is implemented in (2D) computer games and other programs.

## Rendering
It shouldn't be very hard to implement support for cut surfaces in ray tracing or similar techniques, but if you want to use ~~Z~~-buffering as a faster method, that's not that easy. Here are the possible ways to do that:

* You can use something like planar reflections or portal rendering. This option is similar to how they're rendered in Ortal. The idea is to use a virtual camera whenever a cut surface has to be rendered and place its footage there.
* Orisphera doesn't understand Cube Maps or SSR, but they probably can also be used for this purpose.
* Orisphera remembers seeing a video about a mirror rendering technique where the mirror image is placed behind the mirror as a part of the map. Simply doing that here is very restricting as the mirror image can't intersect with normal world. However, you can change the rendered scene as the player moves, so in some cases, that's possible.

## Fields
Many games have gravity. With portals, implementing it might not be very easy.

In general case, you can solve the equations explicitly, but that probably would be way too slow. You can approximate the solution by dissecting the space into parts that you assume to have homogenous field inside. The larger the parts are, the faster but less accurate it would be. You can also use quasi-charge - in this case, quasi-mass.

In cases where the simple solution works, you can use it. In other cases, you can use simple solution to approximate what should happen. That approximation is not very good, but it's probably the fastest possible.

One can also make each object have its own "down" direction. That wouldn't be physically accurate, but games don't have to be.

For gravity, another option is to make it behave like acceleration. That matters with SSSR. (Note that, without smooth spacetime curvature, it's only possible on a flat Earth.) In this case, for example, there can't be one location sticked to a wall and another one lying on the floor.

## Vertical objects
In many games, there are things that are always vertical. One example is the camera rotation: the direction that is up on the screen is always up, and you look up or down when you move your mouse way up or down, respectively. The player's hitbox is also an example of that. Orisphera thinks the best way to do that is to define the directions based on gravity. In no gravity, they can stay like they were before entering it.

## Moving objects on some distance
In some games, you can move objects so that they are always in front of the player on some distance from them. If other objects can pass between them, that's a problem. You can make an exception for portals and make it one of the following when a portal passes there:

* The object disconnects;
* The object moves closer to the player:
* The movement is blocked. (You can think of that as an invisible rigid stick connecting the player with the "held" item);
* It would probably be more interesting if it moved like it should, but in a different place.

## Commands with coordinates
With portals, it would make more sense to not use coordinates to describe places in commands (where to teleport to or summon something) but instead use the way you have to travel to get there.

## Velocity of objects passing through cut surfaces
You should note that the velocity relative to the cut surface is preserved. So, if you have cut surfaces with differently rotated locations[^1], one should rotate the velocity of objects passing through it. One should also add or subtract the difference of the velocities of them, if it can be there[^2]. These points shouldn't be hard to implement, but you may miss that, resulting in bugs.

[^1]: Note that, if it has the strong same-shape requirement, you can't create such cases without already having them.
[^2]: One can imagine a game where one location of a cut surface can't move with a velocity different from the other one. All the implementations Orisphera currently thinks of, except for BlenderP, are like that. In them, there's no principle of relativity. With PoR, the existence of rotated cut surfaces implies the existence of that. In most of them, there can be rotated cut surfaces. Orisphera doesn't have any plans for a game where cut surface locations can be different velocities, but not rotation.

# Metric
With portals, it's harder to find the distance between two points.

Of course, it is the length of the shortest path between two points, which is called a geodesic. However, if we define them as always going straight, they are not always the shortest path. A counterexample is that on a sphere is the longer part of a big circle. Orisphera doesn't know for sure if they are called so. A similar example can be seen in the default starting position of a cut surface if you go the wrong direction along the compactified dimension.

In addition, there are cases where the shortest path goes through a portal. In these cases, if you let an imaginary point travel along it, it may be unable to decide where to go after it. Maybe you can solve this problem by allowing the angle at which you send it to be [[wikipedia:Surreal numbers|surreal]].

(The above paragraph also applies to spaces with impenetrable walls.)

There's a difference between non-optimal paths on a sphere and in otherwise null-curvature spaces with portals and/or compactified dimensions. The former have more optimal paths in any radius-$\varepsilon$ neighborhood. The latter don't for small enough $\varepsilon$.

# Applications if they exist
## Remote moving & matter transfer
With portals, you can make what appears from the outside to be two separate objects to be connected and able to transfer matter between them and probably move one part relative to the other in a controlled way, including not moving at all. You probably can also do the latter using fields, though the interaction with other portals would be different.

To do so, one could just make a piece of space with all the dimensions compactified and two additional cut surfaces (with portals), one location of each of which is in that space, and the other ones are in the parts of the object they're making.

In a simple case, one can also think of this as having the part of the space between them in the compactified area, with one untitled surface protecting the connection rather than two connecting the parts to it.

If you need to make the parts able to move arbitrarily far relative to each other, you need some additional mechanism to make them not collide in the compactified area. This requires some space for one of the ends to move; you can use several compactified areas to do that.

This is also possible in compactificationless versions, although you can't make the parts able to move arbitrarily far relative to each other in them.

## No need for transportation
With portals, most means of transport can become unnecessary. To understand why, one needs to see why we need them.

To explain why we need to travel long distances, let's think of a function that says how many places we can get to by travelling a distance up to a certain one. It is limited to a ball with the center at our starting point, making it grow at most as $O(d^3)$ where _d_ denotes the distance. Moreover, some parts of that ball are too high or too deep underground to have some things there, so for them, it's $O(d^2)$. (For very large distances, it's $O(1)$ if we don't go to space, but in this case, we have already reached enough places.)

Portals remove the restrictions that make that. That function is still limited, but that limit is exponential. It comes from the fact that the number of paths grows exponentially. It's possible to make the function exponential, so you don't need to travel long distances to reach anything on Earth.

We still may need to use transportation to make new places accessible. After that, we can get there without using it.

One problem with portals is not to mess up gravity. If we always have the potential solution, that just means adding some restrictions on how we can use them; with these restrictions, elevators are still needed. However, now Orisphera thinks the superconductor solution is more likely to be correct; with it, some additional measures may be required to prevent the effect described above.

## Spaceship engines
Orisphera has come up with two possible designs for spaceship engines (sources of movement) that use portals. However, the fact that they seem to break the energy conservation law makes them think they probably won't work. Both assume we have the superconductor solution for fields and the strong same-shape requirement.

For one of them, give positive quasi-mass or attached mass or negative quasi-mass and electric quasi-charge to one location of a cut surface, put it in a space with the dimension the spaceship will travel along compactified, restrict it to only move in that direction to prevent it going off course because of inaccuracies, and put the other location in the spaceship. Then, push the spaceship in the desired direction. The location in the "compactified" space will accelerate, and by the strong same-shape condition the location in the spaceship should accelerate, too, accelerating the spaceship. Moreover, the more the spaceship travels, the faster it accelerates, resulting in exponential growth of speed.

The other one can be made by just putting both locations of a cut surface into the spaceship with the vector connecting the locations of the same point and pointing along the desired movement direction and then putting some mass into the back cut surface so that it comes out from the front one; the more mass you put there, the more acceleration it will give. Special relativity makes the locations get farther away in the frame of reference connected to the spaceship as it moves, so the effect isn't as strong as with the original version of the principle of relativity.

## Using one sheet of paper or notebook more conveniently
Sometimes, when doing some calculations on sheets of paper, you have to flip the page and write something based on what was on the previous page. It would be nice to be able to see what there while writing new stuff. Sometimes, you can do that by alternating between two sheets. However, that is usually impossible due to the need to write on the different side of the same page. If you simply fold the paper (which is often also impossible), you will see it upside down, and if you flip the page around a horisontal axis, it's impossible at all, unless you start writing in the middle of the sheet and then use the upper half when the lower one runs out on one of the sides.

Portals offer a solution: place a portal in a way such that you can see the other side while writing.

## Impossible entanglements
_Note that "entanglement" does **not** mean quantum entanglement in the title of this part._

With portals, one could create situations that don't contain them, but are impossible to make otherwise, such as:

* two cups in a position that Orisphera can't describe or find, although they remember seeing that as an image or a rope that was originally;
* a loop tied into a knot or vice versa.

To do so, one could use the following steps:

- Put one location of a cut surface between the handles/parts of the loop;
- Put them in the pose where they appear to pass through each other;
- Make the portal recombine with itself to make it go the other direction;
- Push the handles/parts of the loop further;
- Take the location of the cut surface back out.

Another way is to:

- Wrap a cut surface around one of the handles/parts of the loop;
- Make the portal recombine with itself to temporarily "remove" the part;
- Push the other handle/part of the loop through it;
- Make the portal recombine back and remove it.

These ways are equivalent in the sense that, if we add another time dimension like in the plate trick, we can make a continuous transform from one of them to the other one in it.

With a similar trick, one could put a ship model inside a bottle without re-assembling it. To do so:

- Imagine the space as two sheets layered in a way that going through the cut surface only changes the sheet;
- Put the bottle and ship in the correct position;
- Move the portal in a way that the model passes through it.

This is also possible in compactificationless versions.

## Cutting with a stationary laser
Let's say one has a laser that can "cut" something[^1], but can't move it or the thing you need to cut. In this case, they could make the beam go through a cut surface that moves it. Unfortunately, the strong same-shape requirement makes it hard to cut along curves. Probably the best way to do so is by cutting along a polygonal line. (Note that turning isn't simpler than going to a different place. In the unlikely case the laser footprint is narrow and breaking even thin connections between parts may be difficult, you should cut them with a small margin.)

[^1]see https://physics.stackexchange.com/questions/113431/why-do-lasers-cut-is-this-a-case-of-light-acting-as-matter

## Twisting your own hair
Let's say you grab your hair between your fingers and twist it. With portals, you can twist it by as large of an angle as you like without having to re-grab it. If we don't have the strong same-shape requirement, you can just put your forearm through a cut surface, and then you can grab it with your other hand and use it. With the strong same-shape requirement, that doesn't work, but there is another setup that works regardless of it: put a cut surface that is like in the default position, but with one location rotated $180^\circ$ around its diameter, above your head and spin.

The following one isn't really silly, but you can also use portals to do such things as scratching your own back easily.

## Multiplayer games
With time-travelling portals in real life, like with other means of time-travel, it's possible to create multiplayer games where different players can have different speed of in-game time relative to the real-world time.

One of the uses of this is a game with special relativity.

Another one is PvP where the game temporarily freezes on damage, like in [Hollow Knight](https://en.wikipedia.org/wiki/Hollow_Knight) singleplayer. For this, you can use a weak time-travelling portal in an area with two dimensions compactified that passes through the cut surface used to compactify one of the compactified dimensions and move it across the other compactified dimension by 1 period when a player gets damage with the direction depending on which player that is.

Note that, if the players can see each other's screen, that's a bit weird because they may be able to see what they will do shortly after.

# Uses to explain weird parts in media
There are some parts in media that the authors probably didn't think through, but portals can explain them.

In some animations, the characters consist of disjoined parts. One of the ways it could be is using portals. See the "Remote moving & matter transfer" section above.

In a kind of animation called object shows, some characters have mouths that are hard to explain. It's reasonable that they appeared without much thought put into them. However, one can normally expect the insides of the mouths to be visible behind (for flat ones) or through (for transparent ones) them. Portals give a possibility for how it could be ([This comic](https://www.objectifiedcomic.com/episode/organspace) is probably inspired by that.) Something similar applies to a door in an animated series called The Ama~~z~~ing Digital circus.

# Mentions in other places
Orisphera posted several texts about portals in other places. Below is one of them (removed from the original location):

You can imagine something equivalent to compactification using what I call cut surfaces. The idea is that you cut the space into parts so that you can put the result in the Euclidean space. You can also use this to model conic singularities. Conic singularities (hereafter portals) are a special case of spacetime curving. They have next to nothing to do with black holes. They can exist without spacetime curving around them. In fact, to imagine spacetime curving not in portals, you need a different framework. You can combine it with ours. Portals are something for which the angle you have to go around by to get to the same point isn't 360°. In fact, the sphere compactification in Golly has portals. There are two portals with 90° angles and one with a 180° angle. But portals are more useful with angles that aren't divisors of 360°, such as 720°. In these cases, the reason we need such transportation as metro or cars won't work. (The reason is the upper bound on how fast the volume of a ball can change as its radius increases.) You can even imagine a world with no compactification where it isn't needed. All the places one may want to visit would be in the same place. They would be on different sheets, preventing them from interacting. One would go through cut surfaces to get to another sheet. (Note that there'd be no certain point of where you cross it and switch to a different sheet. It's just where we imagine that happens. It's kinda like New Year.) Compactification alone can't do that, although it may be described as things teleporting. On another note, the fact that spacetime can't curve otherwise makes it matter how gravity works. If the world accelerates upwards (which, without smooth spacetime curving, is only possible on a flat Earth), one would be unable to make, for example, one location of a portal lie on the floor and another one glued to a wall. They would have to accelerate in different directions, making it impossible. If it's a field, you can, but you can't do that in a falling elevator. That would also be bad. If you compactify a dimension in a part of space, wind through it would accelerate itself. To be precise, it would increase its acceleration. To see what changes, one may use what I call quasi-charge. It's the charge that gives the same field in the Euclidean space we use to model it. For the electric field, we wouldn't have this problem: flow of charges would change its acceleration in the opposite direction. On a final note, portals can explain some weird parts in animated movies. It would explain how the insides of Bubble's mouth isn't visible through her in any way and the rooms aren't visible behind the exit door. It would also provide an option for how disconnected parts can be locked to move together with the main part. I don't know how the authors would explain them

(Notes from after writing this: It would be better without “into parts”. I could of mentioned that you can only accelerate portals or have them curved if their angle is divisible by 360°. The last part is unintentionally ambiguous.)

# Coincidences with Portal game series
Orisphera has found two coincidences between portals and the Portal game series. They haven't played them and don't know any coincidences with gameplay. Both are coincidences with its story.

First, Orisphera has seen a summary where it was said that Chell has a gun that can tear space. Untitled surfaces are basically places where we tear the space in our mind and piece it together in a different way.

In addition, Aperture Science worked on instant transportation, and portals make it so that transportation is not needed. This one is basically just the same topic mentioned in both, but Orisphera thinks that knowing not very much about both makes that interesting.

# Trivia
* When this wiki was hosted on Fandom, just before the edit that included renaming untitled surfaces to cut surfaces, they were mentioned a total of 69 times in this article.
  * This count doesn't include the mentions on the image, which they only realised needs fixing way later, after making a different change there.
    * However, it does include the mention in the caption of the image (but not on the image page, which is similar).
    * Versions 1 and 2 of the image have the phrase "Another untitled / surface location" with words aligned in a nice way because the image editor (if you can call it one) they use (Pillow) seems to use a monospace font by default and the corresponding words in different lines have the same length.
