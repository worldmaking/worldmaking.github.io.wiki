
## Why use quaternions?

Quaternions are not intuitive, so why use them?

- Compared to Euler angles, they avoid important ambiguities. In particular, they avoid "Gimbal lock". Consider trying to point North while standing at the North pole; it doesn't matter which direction you stand, they are all pointing north. A quaternion can distinctly represent each of these directions, while Euler angles cannot.
- Compared to using rotation matrices, they are smaller (four rather than nine components), reducing memory, bandwidth, and computation costs. Often the mathematics becomes simpler (e.g. inversion).
- They also permit more accurately smoothed rotations, via Slerp.

Conceptually quaternions are more similar to matrices than to vectors:
	- they can encode a transformation from one coordinate (orientation) frame to another
		- they can be inverted to define the reverse transformation
	- they can be applied to other quatnerions or to vectors
	- you apply them by *multiplication*
	- the order of operation is important 
		- typically to apply rotation `q` to object `v`: `v = q . v` 

## Rotating a vector by a quaternion

One of the most common tasks: take a given vector and rotate it by a quaternion, which is to say, transform it *into* the orientation frame of the quaternion.

In order to let quaternions and vec3s inter-operate, we turn the vector into a "pure" quaternion, in which the vector gains a .w component of zero: `p = vec4(v.x, v.y, v.z, 0.0)`

Then the transformation is defined as: `((q * p) * 1/q).xyz`. (Here `1/q` refers to the conjugate of the quaterion, which for unit quaternions, is just the inverse).

If we can assume that q is a unit quaternion, then the conjugate is obtained by simply negating its x, y, z components. 

Most libraries provide a function for this operation. E.g. in gl-matrix, the function `vec3.transformQuat(v, v, q)`. However it is also rather simple to implement as a standalone function:

```javascript
// q must be a normalized quaternion
// v is a vec3
// out is the resulting vec3
quat_rotate(out, q, v) {
	// first compute p = q * vec4(v, 0):
	let p = vec4.fromValues(
		 q[3]*v[0] + q[1]*v[2] - q[2]*v[1],	// x
		 q[3]*v[1] + q[2]*v[0] - q[0]*v[2],	// y
		 q[3]*v[2] + q[0]*v[1] - q[1]*v[0],	// z
		-q[0]*v[0] - q[1]*v[1] - q[2]*v[2]	// w
		);
	// return p * 1/q:
	out[0] = p[0]*q[3] - p.w*q[0] + p[2]*q[1] - p[1]*q[2];
	out[1] = p[1]*q[3] - p.w*q[1] + p[0]*q[2] - p[2]*q[0];
	out[2] = p[2]*q[3] - p.w*q[2] + p[1]*q[0] - p[0]*q[1];
	return out;
}
```

```cpp
//	q must be a normalized quaternion
template<typename T, glm::precision P>
glm::tvec3<T, P> quat_rotate(glm::quat const & q, glm::tvec3<T, P> & v) {
	glm::tvec4<T, P> p(
		q.w*v.x + q.y*v.z - q.z*v.y,	// x
		q.w*v.y + q.z*v.x - q.x*v.z,	// y
		q.w*v.z + q.x*v.y - q.y*v.x,	// z
		-q.x*v.x - q.y*v.y - q.z*v.z	// w
		);
	return glm::tvec3<T, P>(
		p.x*q.w - p.w*q.x + p.z*q.y - p.y*q.z,	// x
		p.y*q.w - p.w*q.y + p.x*q.z - p.z*q.x,	// y
		p.z*q.w - p.w*q.z + p.y*q.x - p.x*q.y	// z
		);
}
```

## Representation in code

Many libraries provide Quaternion types, however not all store the quaternion in the same order. Most use XYZW ordering, but some use WXYZ. 

Some access components by array notation (`q[0]`), others by name (`q.x`); some allow both.

Usually you can simply write conversion functions between these library implementations.

## Getting the axis vectors from a quaternion

Simply let the quaternion 'q' transform a unit axis vector:

```javascript
// get a unit X axis vector from quaternion 'q':
vec3.transformQuat(axis_x, vec3.fromValues(1, 0, 0), q);
```

However since this is commonly needed, and the vec3 values are all zeroes or ones (thus the algebra can be significantly reduced), it is often worth implementing them as functions. E.g.:

In Javascript, using the gl-matrix library

```javascript
function quat_ux(q) {
	return vec3.fromValues(
		1 - 2 * ((q[1] * q[1]) + (q[2] * q[2])),
		2 * ((q[0] * q[1]) + (q[3] * q[2])),
		2 * ((q[0] * q[2]) - (q[3] * q[1]))
	);
}

function quat_uy(q) {
	return vec3.fromValues(
		2 * ((q[0] * q.y) - (q.w * q.z)),
		1 - 2 * ((q[0] * q[0]) + (q.z * q.z)),
		2 * ((q.y * q.z) + (q.w * q[0]))
	);
}

function quat_uz(q) {
	return vec3.fromValues(
		2 * ((q[0] * q.z) + (q.w * q.y)),
		2 * ((q.y * q.z) - (q.w * q[0])),
		1 - 2 * ((q[0] * q[0]) + (q.y * q.y))
	);
}
```

In C++ (using the GLM library):

```cpp
template<typename T, glm::precision P>
inline glm::tvec3<T, P> quat_ux(glm::tquat<T, P> const & q) {
	return glm::tvec3<T, P>(
		T(1) - T(2) * ((q.y * q.y) + (q.z * q.z)),
		T(2) * ((q.x * q.y) + (q.w * q.z)),
		T(2) * ((q.x * q.z) - (q.w * q.y))
		);
}

template<typename T, glm::precision P>
inline glm::tvec3<T, P> quat_uy(glm::tquat<T, P> const & q) {
	return glm::tvec3<T, P>(
		T(2) * ((q.x * q.y) - (q.w * q.z)),
		T(1) - T(2) * ((q.x * q.x) + (q.z * q.z)),
		T(2) * ((q.y * q.z) + (q.w * q.x))
		);
}

template<typename T, glm::precision P>
inline glm::tvec3<T, P> quat_uz(glm::tquat<T, P> const & q) {
	return glm::tvec3<T, P>(
		T(2) * ((q.x * q.z) + (q.w * q.y)),
		T(2) * ((q.y * q.z) - (q.w * q.x)),
		T(1) - T(2) * ((q.x * q.x) + (q.y * q.y))
		);
}
```

## Averaging

The average of two quaternions can be done simply using SLERP.

For more than two quaternions, here's a solution:

```javascript
// note: this assumes all the quaterions in list are unit quaternions, 
// i.e. they are already normalized.
let qsum = quat.create();
for (let q in list) {	
	// there is an ambiguity in quaternions that q and -q represent the same orientation. 
	// consider similarity to running total and negate if too different
	if (quat.dot(q, qsum) < 0) {
		quat.scale(q, q, -1);
	}
	// now add each x, y, z, w component
	quat.add(qsum, qsum, q); 
}
// since we want a unit vector output anyway, 
// just normalize to get average:
return quat.normalize(qsum, qsum); 
```

[See notes here](http://wiki.unity3d.com/index.php/Averaging_Quaternions_and_Vectors)

## Quaternion from two vectors

```javascript

// create unit quat as the rotation from vec3 u to vec3 v
// and store in 'out'
// u and v need not be unit vectors
function rotationBetweenVectors(out, u, v) {
	let uv = vec3.dot(u, v);
	let uu = vec3.dot(u, u);
	let vv = vec3.dot(v, v);
	let norm = Math.sqrt(uu * vv);
	// real & imaginary components of result:
	let real = norm + uv;
	let imag = vec3.create();
	// handle special case:
	if (real < 1.e-6 * norm) {
		// vectors are opposing, so no particular axis of rotation is preferable
		// (cross product of u and v is ill-defined)
		// just make up any orthogonal axis to u:
		real = 0.;
		if (Math.abs(u[0] > Math.abs(u[2]) {
			vec3.set(imag, -u[1], u[0], 0);
		} else {
			vec3.set(imag, 0, -u[2], u[1]);
		}
	} else {
		// axis of rotation is simply cross product of u,v:
		vec3.cross(imag, u, v);
	}

	return quat.normalize(out, quat.set(out, imag.x, imag.y, imag.z, real));
}
```

[See notes here](http://lolengine.net/blog/2014/02/24/quaternion-from-two-vectors-final)
