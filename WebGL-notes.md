WebGL supports hardware-accelerated (i.e. GPU-based) 3D graphics in the browser, with a very similar interface and comparable performance to desktop-based rendering in OpenGL/OpenGLES.

### Recommended version: WebGL2

- [Supports 3D textures, VAO, non-power-of-2 textures, depth textures, multiple draw buffers, instancing, ...](https://webgl2fundamentals.org/webgl/lessons/webgl2-whats-new.html), i.e. mostly equivalent to Desktop OpenGL 3.2
- [Supported on all Chromes, Firefox, and can be enabled on some others](https://caniuse.com/#search=webgl2)
	- [Does your browser support WebGL2?](https://get.webgl.org/webgl2/)

### Learning resources:

- [WebGL2 fundamentals](https://webgl2fundamentals.org/)
- [WebGL fundamentals](https://webglfundamentals.org/) -- for WebGL1

[Here's a minimal sample](https://codepen.io/grrrwaaa/pen/bmmGjL)

WebGL itself is somewhat low-level, and often fiddly to use (and hard to debug); for this reason many projects use higher-level "wrapper" libraries such as Three.js, Bablyon.js, ReactVR, A-Frame etc. 

### [Three.js](https://threejs.org/)

Probably the widest-used library for working with WebGL. Whereas the WebGL (and OpenGL) APIs are relatively low-level and state-based, Three.js offers a more mid-level object-based interface, including a "scene-graph".

**Note: WebGL2 support is still "in progress" and quite a few features don't seem to be active yet (late 2018).**

- [Documentation](https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene)
- [Amazing collection of examples](https://threejs.org/examples/)

[Minimal Three.js example](https://codepen.io/grrrwaaa/pen/aRROqG?editors=0110)

At the heart of any Three.js project is an animation loop in which a `THREE.WebGLRenderer` takes a `THREE.Camera` and a `THREE.Scene` to actually draw to the screen. Properties of the camera and members of the scene may also be modified within the animation loop:

```javascript
function render() {
	// update members & properties of the scene here for animation
	// TODO

	// now render the scene:
	renderer.render(scene, camera);
}
renderer.setAnimationLoop(render);
```

Before this loop there will be setup code to define the renderer, the camera, and the scene. Three.js' ontology is roughly as follows:

- Renderer (THREE.WebGLRenderer)
- Camera (THREE.PerspectiveCamera, THREE.OrthographicCamera, THREE.StereoCamera, etc.)
- Scene (THREE.Scene)
	- Meshes (THREE.Mesh or THREE.SkinnedMesh)
		- Geometry (THREE has lots of built-in geometry types from simple BoxGeometry to arbitrary BufferGeometry)
		- Material (THREE has lots of built-in material types from MeshBasicMaterial to customized ShaderMaterial)
	- Lights (THREE has several light types to choose from)
	- Possibly other scene entities

A brief example:

```javascript
let renderer = new THREE.WebGLRenderer({
	// various options here
	// render to the HTML element <canvas id="webgl-canvas"></canvas> in your page:
	canvas: document.getElementById("webgl-canvas"),
});

// create camera
// (there are other kinds of cameras available, but this is a typical example)
let camera = new THREE.PerspectiveCamera( 75, window.innerWidth / window.innerHeight, 0.1, 1000 );
// configure camera, e.g. move it back from the origin:
camera.position.z = 5;

let scene = new THREE.Scene();
// configure scene

// e.g. create a Mesh, 
// from a Geometry (the actual shape, defined by built-in shapes, or by writing Buffers) 
// and a Material (how it looks, defined by buit-in Material types, or by writing Shaders)
// and add to the scene:
var geometry = new THREE.BoxGeometry(1, 1, 1);
var material = new THREE.MeshPhongMaterial({ 
	color: "#fff", 
	flatShading: true, 
	overdraw: 0.5, 
	shininess: 0 
});
var cube = new THREE.Mesh( geometry, material );
scene.add( cube );

// e.g. add some lights to the scene:
let ambientLight = new THREE.AmbientLight("#666");
scene.add( ambientLight );

let directionalLight = new THREE.DirectionalLight("#fff", 0.5);
directionalLight.position.set(3, 2, 1);
scene.add( directionalLight );

function render() {
	// update members & properties of the scene here for animation
	// e.g.
	cube.rotation.x += 0.01;
	cube.rotation.y += 0.01;

	// now render the scene:
	renderer.render(scene, camera);
}
renderer.setAnimationLoop(render);
```

A typical `resize` function might look like this:

```javascript
renderer.setSize( window.innerWidth, window.innerHeight );
window.addEventListener('resize', function() {
	const w = window.innerWidth, h = window.innerHeight;
	renderer.setSize(w, h);
	camera.aspect = w / h;
	camera.updateProjectionMatrix();
});
```
