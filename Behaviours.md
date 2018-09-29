# Terminology

## Behaviour

A `When` with many `Thens`.

![](http://cl.ly/image/1l3a0t0Z0c0p/Image%202014-11-21%20at%204.47.59%20PM.png)

## When

An event. Has a `Statement` and many `Then`s

![](http://cl.ly/image/331O421y1U41/download/Image%202014-11-21%20at%204.41.46%20PM.png)

## Then

An action taken in response to a `When`. Has a single `Statement`.

![](http://cl.ly/image/0G2r3o2h2Z1t/Image%202014-11-21%20at%204.47.47%20PM.png)

## Statement

A string containing multiple `Expression`'s similar to a Madlib. `When`'s and `Then`'s both have a single `Statement`.

![](http://cl.ly/image/0k1M0a3D3e0i/Image%202014-11-21%20at%204.48.23%20PM.png)
![](http://cl.ly/image/0r3q3J2F2L1o/Image%202014-11-21%20at%204.48.33%20PM.png)

## Expression

A blank in a `Statement`. Can be a simple value like a color or an advanced value like javascript. When an advanced value can contain many `Token`s. Still need to figure out better how these relate. See "Expressions need to relate." section.

![](http://cl.ly/image/1N0L1u3Z1T1s/Image%202014-11-21%20at%204.48.51%20PM.png)

## Token

A draggable value with a type. Can exist within javascript. Could represent something like an object on the stage or a timeline or a property. `Token`'s are suggested to the user when editing an expression in advanced mode. A `Satement` can expose a `Token`. For example the create new object statement could expose the newly created object as a `Token`. And the slider value changed `Statement` could expose the current slider value as a `Token`.

![](http://cl.ly/image/1Q0W3t0Y082v/Image%202014-11-21%20at%204.48.59%20PM.png)
