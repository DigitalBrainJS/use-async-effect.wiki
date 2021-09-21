Using `useAsyncDeepState` hook you can mutate internal state values directly in the following way ([Live Demo](https://codesandbox.io/s/use-async-deep-state2-mv3be?file=/src/TestComponent.js)):

```js
import React, { useEffect } from "react";
import { useAsyncDeepState } from "use-async-effect2";

function TestComponent() {
  const [state, setState] = useAsyncDeepState({
    items: []
  });

  useEffect(() => {
    console.log(`state has been changed (${JSON.stringify(state)})`);
  }, [state]);

  const addItem = async () => {
    state.items.push({
      name: "Mad Max",
      age: 35,
      added: Date.now()
    });
    setState(true); // we changed the state, so let's notify React about it
  };

  return (
    <div className="component">
      <div className="caption">useAsyncDeepState demo</div>
      <ul>
        {state.items.map((item, index) => (
          <li key={index}>{JSON.stringify(item, null, 2)}</li>
        ))}
      </ul>
      <button onClick={() => addItem()}>Add item</button>
    </div>
  );
}
```