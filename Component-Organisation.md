This project differs from Network Canvas in that it attempts to use subcomponents for organisation rather than the container/component structure. However there's no reason not to use this split within the components. e.g.

```
|- MyComponent/
   |- index.js (container component)
   |- SubComponent.js (stateless component)
```

Usage:

```jsx
import MyComponent from './components/MyComponent';

const () => (<MyComponent />);
```

Another pattern that fits this nested structure is to make collections of components:

```
|- MyCollection/
   |- index.js (exports all sub components)
   |- TypeA.js
   |- TypeB.js
   |- TypeC.js
```

Usage:

```jsx
import { TypeA, TypeB } from './components/MyCollection';

const () => (
  <div>
    <TypeA />
    <TypeB />
  </div>
);
```