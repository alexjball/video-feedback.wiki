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

The portal is backed by textures to store its view of the world at a point in time. Since the portal can be an arbitrary region in the plane, the most efficient storage and rendering of the portal may not be a single `(u, v) => (x, y)` mapping. Instead, the backing textures are broken into regions, each associated with an affine `(u, v) => (x, y)` map.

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

- Adjacent portal faces do not necessarily map to adjacent coordinates in UV space
- portal view effects vs in-loop effects
- Additional information about the spacemap can be computed by the portal rendering process. 