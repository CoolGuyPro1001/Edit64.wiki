# Vector3
It's just three floats. Names are either (x, y, z) for coordinates, (pitch, yaw, roll) for rotation, or (direct, side, vertical) for relative direction.

For more information about the coordinate system, see [link]

Type: Struct

Path: <Common/Units.h>

## Constructors
* [Vector2](#vector3)()
* [Vector2](#vector3xyz)()

## Variables
* union{float *x*, *pitch*, *direct*}
* union{float *y*, *yaw*, *side*}
* union{float *z*, *roll*, *vertical*}

## Functions
* Vector2 [*ToVector2*](#tovector2)()

## Operators
* bool [operator==](#==)(const Vector3& *v*) const
* bool [operator!=](#!=)(const Vector3& *v*) const
* bool [operator>](#>)(const Vector3& *v*) const
* bool [operator>=](#>=)(const Vector3& *v*) const
* bool [operator<](#<)(const Vector3& *v*) const
* bool [operator<=](#<=)(const Vector3& *v*) const
* void [operator=](#=)(const Vector3& *v*)
* void [operator+=](#+=)(const Vector3& *v*)
* void [operator-=](#-=)(const Vector3& *v*)
* void [operator*=](#*=)(const Vector3& *v*)
* void [operator/=](#/=)(const Vector3& *v*)
* Vector3 [operator+](#+)(const Vector3& *v*) const
* Vector3 [operator-](#-)(const Vector3& *v*) const
* Vector3 [operator*](#*)(const Vector3& *v*) const
* Vector3 [operator/](#/)(const Vector3& *v*) const

***

<a name="vector3"></a>
### Vector3()
* Description: Creates an empty Vector3. All values will be zero.

<a name="vector3xyz"></a>
### Vector3(float x, float y, float z)
* Description: Creates a Vector3 with given numbers.
* Parameters: 
    * float *x* (Also for pitch and direct)
    * float *y* (Also for yaw and side)
    * float *z* (Also for roll and vertical)

<a name="tovector2"></a>
### ToVector2() const
* Description: Produces a Vector2. The variable z is gets thrown out.

<a name="=="></a>
### bool Operator (==)(const Vector3& *v*) const
* Description: Only true when both x's match, both y's match, and both z's match.

<a name="!="></a>
### bool Operator (!=)(const Vector3& *v*) const
* Description: Only true when at least one of the variables doesn't match.

<a name="!="></a>
### bool Operator (!=)(const Vector3& *v*) const
* Description: Only true when at least one of the variables doesn't match.

<a name="!="></a>
### bool Operator (!=)(const Vector3& *v*) const
* Description: Only true when at least one of the variables doesn't match.

<a name="!="></a>
### bool Operator (!=)(const Vector3& *v*) const
* Description: Only true when at least one of the variables doesn't match.

<a name="="></a>
### void Operator (=)
* Description: Copy from another Vector3


