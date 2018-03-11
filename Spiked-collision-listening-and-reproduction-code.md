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