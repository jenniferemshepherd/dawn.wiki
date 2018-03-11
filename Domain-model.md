A page for keeping the discussion going re our class structure.

I (Roland (big surprise!)) have some thoughts on how we could further improve our class' adherence to SOLID. I'm aware that my drive to do this has probably been excessive at times so I haven't added this as an issue so as not to alarm everyone. I should add that I love our code as it is, and this is really the obnoxious perfectionist in me always trying to push through to another level, even when it might be really stressful or unpleasant. I love stressful or unpleasant.  

Thoughts are below - but I just want to clarify I'd really welcome feedback/discussion/debate/insults/personal criticisms/hate speech/death threats/emoji reactions on any and all of this.

There's quite a lot to digest so it might not make any sense at all - it took a while to write. 

- the `CellFactory` module is currently acting as both a _listener_ and a _factory_. Perhaps we could extract its _listener_ responsibilities to a new module, called something like `CollisionOccurred`, which 'does stuff' with the event object. This could have a method `CollisionOccurred.action(event)` which does the following:
    - if one of the colliders is a boundary, do nothing; otherwise
    - find out which cells collided from the `event` object; and
    - call `cellFactory.create(parent1, parent2)` with those two cells.

- in a similar vein, the `Grow`, `Animator` and WIP `Age` modules are also all acting as both _listeners_ and _doers_. If we extracted their _listener_ responsibilities to a **single** new module, this could be named something like `EngineUpdated`. Then this could have a method `EngineUpdated.action(event)`, which:
    - calls `animator.animate()` to apply forces to all of the cells;
    - calls `ager.age()` to age all of the cells; 
    - calls `grower.grow()` to grow all of the cells; and
    - anything else we might want to do after every update of the game's engine!

If we were to adopt a structure like the above, `dawn.js` would then look something like this:

```javascript
// please note I have omitted essential code that is in dawn.js because i cba

// instantiate our core objects
var cellRepository = new CellRepository();
var animator = new Animator(cellRepository);
var grower = new Grower(cellRepository);
var ager = new Ager(cellRepository);
var cellFactory = new CellFactory(cellRepository, simulation);

// instantiate our listeners 
var engineUpdated = new EngineUpdated(animator, grower, ager);
var collisionOccurred = new CollisionOccurred(cellRepository, cellFactory);

// register our listeners 
eventController.register('afterUpdate', engineUpdated);
eventController.register('collisionStart', collisionOccurred); 

// rest of the code to setup and start the simulation here
```
Just to clarify, I'm not suggesting we do this for the purpose of 'shortening' `dawn.js`. More because I wonder whether some day we might want to register even more listeners, or carry out even more actions when an event is heard? 

What about something like `sounder.makeSound()` to make sounds when cells collide? Or `cellBattler.fight()` to damage cells' health/lifespan? Or `cellReaper.kill()` to remove aged or beaten cells? This level of abstraction could make that sort of thing easier to code, test and maintain.
