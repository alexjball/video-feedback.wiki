# Feedback Process State Tree

[Portal Lifecycle](portal-lifecycle) analyzed the state of the entire feedback process. The end of the page revealed that the process can be modeled as a graph of states and transitions. This is not a real state machine because we've only identified one type of state. Or rather, it is a real state machine where we assume every state transition generates a different type of state, and the type is specified by the information content of the portal state.

Since each state transition results in a unique state, the state graph is actually a tree (we can never return to a previous state). Furthermore, we can't describe each node in the tree until its state has been computed (when we transition to it), so the state tree is built as we apply transitions. Thus, the state tree provides a time-ordered history of the system. 

# Separation of Concerns

The state tree suggests that we separate concerns between nodes and transitions. Nodes should represent the state of the portal and transitions should represent actions that create new nodes from existing ones. Based on the usage discussion in [Portal Lifecycle](portal-lifecycle), portal state is given primarily by:

- Portal geometry
- Texture mapping
- Destination-source mapping 
- Backing textures

Notably, portal state does not include complete spacemap information, per-pixel effect information, or scene information related to rendering to the backing textures. None of this information is necessary to describe what the portal looks like. It *is*, however, necessary for creating new portal states, i.e. transitions:

- Applying shader passes: `applyPass`
- Rendering to the portal backing textures (iterating the feedback loop): `step`

Transitions have their own state given by the arguments to each transition method. Thus transitions represent the public interface of the portal. It is impossible to enforce persistence of transition state without controlling external arguments such as three.js scene objects, so that responsibility is left to the client. 

# State Correlation as a Function of Path Length

The tree state tree model is only useful if the correlation of information between two states increases as the number of transitions separating them decreases. Intuitively, nearby states should look related to one another. If they do not, the state tree only provides a playback record. The common case is that states *will* be correlated, since spacemaps, portal shapes, and backing textures change incrementally. 

# Immutability of Portal State

It would be nice if the portal interface behaved like we expect the state tree to, namely that any change in portal state results in a new node in the tree. This means that node objects should be immutable. This is easy when state is a lightweight object. Portal state, however, includes significant texture data and nested three.js objects. Memory is also split between the CPU and GPU. To support efficient immutable portals, we can give each portal object a reference to a shared storage/manager object that facilitates data/reference sharing and lazy copying of data. The manager is created when the portal constructor is called. Portal methods that return portals (transition methods and copy operations) create portals that share its storage manager.

# Portal Lifespan

Storing data on every portal state would use an unsustainable amount of memory. Therefore, we only store data for the most recently created portal (the head portal) and portals marked as active. 

Specifically, each portal can be in the following life cycle states: `head`, `active`, and `dead`. Allowed state transitions are `activate`, `dispose`, and `timeStep`. The state machine for life cycle states is shown below. `dispose` always sends to `dead`, `head` dies after the first time step, and active portals are persisted between time steps. An error is  thrown if a dead portal tries to be activated or time stepped. Since there is not useful information in a dead portal, references to dead portals should not be kept. Once all portals associated with a portal storage manager are dead, the manager releases all its resources, since there is no way to create new portals.

Since Javascript doesn't support destructors, explicit disposal is necessary.

# Portal Interface

```javascript
class Portal {
Portal(geometry, backingTexture);
Portal(otherPortal);

Portal copy();
Portal applyPass(shader, useContiguousTexture);
Portal step(renderFunction, spacemap, useContiguousTexture, computeAuxillaryData);

void activate();
void dispose();
Boolean isActivated();
Boolean isDisposed();
Boolean isHead();
}
```

The portal state above does not consider the state required to display the portal, including any render-time fragment shaders. Ideally, this is managed by the client using standard three.js interfaces. That would mean that the portal object has to expose its inner data, potentially for modification, which is not good for immutability. Additionally, there is a difference between making copies of nodes and copies of the portal for display. This suggests making a read-only view of the portal for the purposes of display. The backing texture and shape of the view would be bound to the portal node that created it. disposal of the view does not effect the portal, but disposal of the portal disposes the view. It does not make sense to allow updating the view to a new portal node, since that induces a parallel state tree for the portal view. It *does* make sense to allow the view either to bind to a specific node or to follow transitions starting at a specific node. This way, one could make a bunch of views on the head and it would automatically update as transitions are defined. This is more-or-less a convenience method though, and shouldn't be implemented immediately. It depends on the cost of updating a view vs. replacing a view with a new one.

[portal-lifecycle]: https://github.com/aljaball/video-feedback/wiki/Portal-Lifecycle