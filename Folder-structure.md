I'd like to propose a new folder structure to organise our code. Currently everything is in a 'models' folder, but they aren't all _really_ models. 

I haven't made this as an issue because I don't want to overwhelm everyone with issues - just get the conversation started about something that isn't absolutely critical but could result in a better repo.

While I'm here, I'd also like to suggest making filenames all lowercase. I know Makers has showed us something different but I can't find [anything](https://stackoverflow.com/questions/7273316/what-is-the-javascript-filename-naming-convention) to back up their convention.  

I think something like the below could be good. It might help everyone organise the code base in their heads - I know it would help me!

```
dawn
├── models
│    ├── cell.js
│    ├── gait.js
│    └── age.js
├── controllers
│    ├── event-controller.js
│    └── simulation.js
├── factories
│    └── cell-factory.js
├── listeners
│    ├── birth-cell.js
│    ├── animate-cells.js
│    ├── age-cells.js
│    ├── reap-cells.js
│    └── grow-cells.js
├── repositories
│    └── cell-repository.js
├── decorators
│    ├── decorated-engine.js
│    └── decorated-renderer.js
├── public
│    └── dawn_stylesheet.css
├── spec
│    ├── all of our spec files!
├── views
│    ├── dawn.js
│    └── dawn.html
└── package-lock.json
└── package.json
└── SpecRunner.html
```