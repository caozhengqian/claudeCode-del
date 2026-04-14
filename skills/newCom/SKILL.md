---
name: newCom
description: 生成带有生命周期的react组件
---

When explaining code, always include:

1. **生成hooks组件**: 
```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light1');

function App() {
  return (
    <ThemeContext.Provider value="dark1">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div>Current theme: {theme}</div>;
}
```