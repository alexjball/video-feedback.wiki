# Introduction

Rendering and updating portals require off-screen rendering and a lot of logic that can be hidden from the user. The user is more likely to want to alter the display process than the feedback process, so the portal interface should be as close as possible to three.js objects. As compared to a three.js `Mesh`, portals

- Are always associated with a texture or set of textures
- Are associated with a state in a discrete-time process
- Have a high-dimensional and highly dynamic state given by the backing textures, texture updating procedure, and the states of any objects that feed back into the backing textures

three.js represents render objects with a geometry and a material. We can match this idiom by separating the portal into the part that implements the feedback process and the part that renders the portal. The latter can be represented as a geometry with appropriate texture mapping plus a material with the backing textures bound to it. The former is more complicated...

I like thinking about portal views as describing individual time-indexed states in the feedback process. Ideally, their state will be completely decoupled from the process state. 

```javascript
portalProcess = new Portal(...); // Portal feedback process
portalView = portal.view();      // Portal view of initial state
scene.add(portalView);          
portalProcess.step(...);         // Time-step
portalView2 = portal.view();     // Portal view of new state
scene.remove(portalView);        // Replace old portal view 
scene.add(portalView2);
portalView2.dispose();           // Free resources
```

# Feedback Process Minimal State

Portal implementation will be easiest if we minimize redundancy in process state. This requires decoupling state components as much as possible and preferring a low-level interface.

## Spacemap

Conceptually, a portal is a region in a plane that displays possibly-altered visual information from a source. In all analyses done so far, the visual information is sourced from coordinates computed by applying a piecewise affine transformation, called a spacemap, to the coordinates in the portal region. Therefore, a real camera-monitor experimental setup would correspond to a rectangular portal with a single affine transform over the entire plane that maps the location of a pixel in the monitor to the location of the physical object it is displaying.

The above model 2-dimensional in the sense that the portal must lie in a plane and the transform maps only within that plane. The model is implemented in 3D graphics environments by using orthographic projection with the camera axis perpendicular to the portal plane and the near/far clipping planes set to include all desired objects. This differs from perspective projection used in real camera systems. However, perspective projection does not fundamentally alter the observable phenomena and makes it more difficult to reason about what is and is not fed back into the portal, so we only consider orthographic projection. **TODO:** Finally, it would be possible to allow non-parallel portal and source planes, but the difficulty would be to ensure all spacemap rotation information is stored in the spacemap. This would also complicate the source-destination mapping.

## Backing Textures

The portal is backed by textures to store its view of the world at a point in time. Since the portal can be an arbitrary region in the plane, the most efficient storage and rendering of the portal may not be a single `(u, v) => (x, y)` mapping. Instead, the backing textures are broken into regions, each associated with an affine `(u, v) => (x, y)` map. These regions are easiest to specify as rectangles, so the texture is broken into a set of non-overlapping rectangles, each associated with an affine transform:

```javascript
// For each texture...
[{
    u: 0,          // lower left u 
    v: 0,          // lower left u
    du: 0.5,       // width
    dv: 0.4,       // height
    worldMatrix: A // 3x3 affine matrix
}, ...]
```

## Render Delegate

The responsibility of rendering the source of the portal is delegated to an external interface. This will be similar to `THREE.WebGLRenderer.render`, except that scene management is the delegate's responsibility and is therefore not part of the signature, and there are additional constraints on the passed in camera and render target:

```javascript
// camera has its world and projection matrices up to date and has no parent.
// Near and far clipping planes should be set as needed.
// renderTarget has a viewport, scissor box, and stencil set which should be respected.
portalProcess.step(render(OrthographicCamera camera, WebGLRenderTarget renderTarget), ...);
```

Since the portal may update its backing textures in multiple passes, `render` should be pure. 

There inevitably must be cyclic information flow to achieve feedback. This would be accomplished by the render delegate including a portal view object in its scene graph. Note that we avoid explicitly giving either `portalProcess` or the `render` delegate a reference to the other. This reduces coupling, allows references to be passed down a hierarchy, and limits cyclic information flow to pixel data only.

## Fragment Shader(s)

A lot of the Wow-factor of video feedback is a result of per-pixel effects applied to the backing textures. As a result, modifying these effects should be easy, which means we should support one or more stages of fragment shading after the initial portal render passes. Interface design is guided by the following:

1. Adjacent portal faces do not necessarily map to adjacent coordinates in UV space. 
2. Effects applied at this point are baked into the backing textures, so every view will contain the effects.
3. It can be useful to know additional per-pixel data such as the destination-source mapping and pixel age (how many iterations a given pixel has gone through the feedback loop).

The impact of each of these points depends on how the user uses the portal in their application, which is outside the concerns of the feedback process.

The first concern can be solved by rendering the portal to a single contiguous texture, which is itself a trivial shader pass. Then, additional shader passes can assume contiguous UV mapping. Note that this would change the UV mapping of the portal view. Moreover, it is also conceivable that one would want to apply multiple shader passes but can handle non-contiguous textures. Thus providing an interface like `applyPass(shader, renderToContiguous)` would allow for both possibilities. `renderToContiguous` could also be added to `portalProcess.step` to force contiguous backing textures.

The second concern alludes to the rendering history of a portal's visual state. Each modification of state, either a time step or a shader pass, results in a new portal view state. Depending on the requirements of the application, it can be useful to apply a set of effects to the portal itself, so that those effects are included in all views, including those that participate in feedback. It could also be useful to use separate effects for feedback and display to the user. Generally, we can think of each portal state as a distinct node and each state transition as a directed edge, defining a tree. Changing the state of the portal adds a node and an edge, and nominally requires allocating memory for the updated backing textures. Nodes can be disposed to reclaim their resources, so in practice memory usage is reasonable. 

At any given time, one node is marked as the process node, or the node that represents the current state of the feedback process. Creating a view marks the process node. Updating the portal process creates a new node, marks it as the process node, and unmarks the process-ness of the previous node. Any state transition is allowed from the portal process node, but only shader transitions are allowed from view nodes. Memory associated with a node is deallocated when it is unmarked. Therefore, process nodes without views are deallocated immediately after time stepping.

**TODO:** Reevaluate the need to separate the process and view nodes. There is likely still value in keeping a lightweight view object, but perhaps allowing feedback processes to split is a good idea (especially if implementing state space searches)...

The third concern involves making additional data available to the fragment shader. This requires additional attributes on the geometry that represents the portal. This information needs to be calculated as part of the rendering process. Pixel age can either be stored in the alpha channel of the backing textures (for 8 bits of history) or as a separate texture (for 24 bits of history). `portalProcess.step` should be extended to support an `option` object which specifies these choices, as the need can vary based on the user application. This discussion should probably go somewhere else.

# Portal State

The previous section analyzed the state of the entire feedback process. The end of the section revealed that the process can be modeled efficiently as a graph of states and transitions. This is not a real state machine because we've only identified one type of state. Equivalently, we assume every state transition generates a different type of state, where the type is specified by the information content of the portal state.

Since each state transition results in a unique state, the state graph is actually a tree (we can never return to a previous state). Furthermore, we can't describe each node in the tree until its state has been computed (when we transition to it), so the state tree is built as we apply transitions. Thus, the state tree provides a time ordering of the system. 