A page for keeping the discussion going re our class structure with respect to our listeners.

I (Roland (big surprise!)) have some thoughts on how we could further improve our class' adherence to SOLID. I'm aware that my drive to do this has probably been excessive at times so I haven't added this as an issue so as not to alarm everyone. I should add that I love our code as it is, and this is really the obnoxious perfectionist in me always trying to push through to another level, even when it might be really stressful or unpleasant. I love stressful or unpleasant.  

Thoughts are below - but I just want to clarify I'd really welcome feedback/discussion/debate/insults/personal criticisms/hate speech/death threats/emoji reactions on any and all of this.

There's quite a lot to digest so it might not make any sense at all - it took a while to write. 

- the `CellFactory` module is currently acting as both a _listener_ and a _factory_. Perhaps we could extract its _listener_ responsibilities to a new module, called something like `CellBirth`, which has a method `CellBirth.action(event)` doing the following:
    - if one of the colliders is a boundary, do nothing; otherwise
    - find out which cells collided from the `event` object; and
    - call `cellFactory.create(parent1, parent2)` with those two cells.

- on the other hand, the `Animator`, `Grow`, and WIP `Age` modules really _only_ are _listeners_. They are performing a simple task for an event. I'd suggest we simply rename these to `AnimateCells`, `GrowCells` and `AgeCells` to match `CellBirth` and wang them into the proposed '[listeners](https://github.com/jenniferemshepherd/dawn/wiki/Folder-structure)' directory to help us understand these concerns mentally.
    
If we were to adopt a structure like the above, `dawn.js` would then look something like this:

```javascript
// please note I have omitted essential code that is in dawn.js because i cba

// instantiate our core objects
var cellRepository = new CellRepository();
var cellFactory = new CellFactory(cellRepository, simulation);

// instantiate our listeners
var birthCell = new BirthCell(cellFactory);
var animateCells = new AnimateCells(cellRepository);
var growCells = new GrowCells(cellRepository);
var ageCells = new AgeCells(cellRepository);

// register our listeners 
eventController.register('collisionStart', birthCell); 
eventController.register('afterUpdate', animateCells);
eventController.register('afterUpdate', growCells);
eventController.register('afterUpdate', ageCells);

// rest of the code to setup and start the simulation here
```
What other listeners might we want to register?

What about something like `hearCells` to make the cells' sounds? Or `killAgedCells` to remove cells that are too old? 

Even further - what about a `ResolveCollision` listener? When it hears a collision `'collisionStart'`, it decides whether to birth a cell or damage one of the cells? Then it could fire a [custom event](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent) e.g. `'cellsReproduce'` or `'cellsFight'` to the engine. We can register listeners for these events like `birthCell` (above) and `battleCells`.