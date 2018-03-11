Just some thoughts regarding the standards to which our code is written:

Currently we're using a fairly old school version of the module pattern. It might look impressive (job points) if we can update to ECMAScript 6 (ES6)

The benefits of this are:
- Code would be written to more modern standards, which looks good to anyone looking at our repo.
- Wouldn't need to require each of our scripts in dawn.html! With ES6, the scripts can actually export themselves to dawn.html!
- Cleaner separation of concerns in terms of dependencies (e.g. matter, polycell, jQuery, the whole gang).
- Could give each of us something to talk about in nasty technical questions in job interviews.

I'd also suggest, while we're at it, getting jasmine to run in the console.

I (Roland) am happy to try and sort this post-freeze as being open to new technologies and standards is something I want to get better at.