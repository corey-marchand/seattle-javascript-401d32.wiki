State Hook

```
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

Effect Hook
```
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

Rules of Hooks

* Hooks are JavaScript functions, but they impose two additional 
  rules:

    1. Only call Hooks at the top level. Don’t call Hooks inside 
       loops, conditions, or nested functions.
    2. Only call Hooks from React function components. Don’t 
       call Hooks from regular JavaScript functions. (There is 
       just one other valid place to call Hooks — your own 
       custom Hooks. We’ll learn about them in a moment.)
