# dawn.js
```
// instantiate our objects
var decoratedEngine = new DecoratedEngine();
var renderer = Matter.Render.create({element: document.body, engine: decoratedEngine.matterEngine()});
var eventController = new EventController();
var animator = new Animator();
var simulation = new Simulation(decoratedEngine, renderer);
var cellRepository = new CellRepository();
var cellFactory = new CellFactory();
cellFactory.create(cellRepository)
cellFactory.create(cellRepository)
cellFactory.create(cellRepository)
cellFactory.create(cellRepository)

cellRepository.store().forEach(function(cell) {
  simulation.addToWorld(cell);
});

// register our listener
eventController.register(decoratedEngine.matterEngine(), 'afterUpdate', animator, cellRepository);


var fertile = true;
var timeArray = [];

Matter.Events.on(decoratedEngine.matterEngine(), 'collisionStart', function(event) {

  var time = decoratedEngine.matterEngine().timing.timestamp;

  if (event.pairs[0].bodyA.label !== 'Rectangle Body') {
    if (time > timeArray[timeArray.length - 1] + 1000) {
      fertile = true;
    }

    if (fertile) {
      var cell = cellFactory.create(cellRepository);
      simulation.addToWorld(cell);
      fertile = false;
      timeArray.push(time);
    }
  }

});

// run things
simulation.setup()
simulation.run();
```

# CellFactory.js
```
'use strict';

(function(exports) {

  function CellFactory() {
  };

  CellFactory.prototype.create = function(cellRepository) {

    var vectorArray = []
    var i;

    for (i = 0; i < Math.ceil(Math.random() * 20); i++) {
      vectorArray.push(Matter.Vector.create(100 * Math.random(), 100 * Math.random()));
    }

    var cell = new Cell(Matter.Bodies.fromVertices(150, 200, vectorArray), new Gait());
    cellRepository.add(cell);
    return cell;
  };

  exports.CellFactory = CellFactory;

})(this);

```