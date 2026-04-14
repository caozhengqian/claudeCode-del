# React Skill - React 开发技能指南

基于 React 官方中文文档 (https://zh-hans.react.dev/) 整理的 React 开发核心技能和知识要点。

## 1. React 核心概念

### 1.1 什么是 React
- React 是一个用于构建用户界面的 JavaScript 库
- 采用组件化开发模式
- 使用 JSX 语法扩展
- 基于虚拟 DOM 实现高效更新

### 1.2 JSX 语法
```jsx
const element = <h1>Hello, React!</h1>;
```

### 1.3 组件化思想
- 函数组件
- 类组件
- 组件组合

## 2. 组件开发

### 2.1 函数组件
```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

### 2.2 类组件
```jsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

## 3. React Hooks（核心）

### 3.1 useState - 状态管理
```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### 3.2 useEffect - 副作用处理
```jsx
import { useState, useEffect } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
    
    // 清理函数
    return () => clearInterval(interval);
  }, []); // 空依赖数组表示只运行一次
}
```

### 3.3 useContext - 上下文共享
```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div>Current theme: {theme}</div>;
}
```

### 3.4 useRef - 引用DOM或值
```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus Input</button>
    </>
  );
}
```

### 3.5 useMemo & useCallback - 性能优化
```jsx
import { useMemo, useCallback, useState } from 'react';

function ExpensiveComponent({ list }) {
  const sortedList = useMemo(() => {
    return list.sort((a, b) => a - b);
  }, [list]); // 只有当list变化时才重新计算

  const handleClick = useCallback(() => {
    console.log('Clicked!');
  }, []); // 函数记忆化

  return <div>{sortedList.join(', ')}</div>;
}
```

## 4. 状态管理

### 4.1 组件状态 (useState)
- 局部状态管理
- 适合单个组件内部状态

### 4.2 上下文状态 (useContext + useState)
- 跨组件状态共享
- 适合主题、用户信息等全局状态

### 4.3 状态提升
- 将状态提升到共同的父组件
- 通过props向下传递

## 5. 事件处理

```jsx
function Button() {
  const handleClick = (event) => {
    event.preventDefault();
    console.log('Button clicked!');
  };

  return <button onClick={handleClick}>Click Me</button>;
}
```

## 6. 条件渲染

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please sign in.</h1>;
}

// 或使用三元运算符
function Message({ hasError }) {
  return (
    <div>
      {hasError ? <ErrorMsg /> : <SuccessMsg />}
    </div>
  );
}
```

## 7. 列表渲染

```jsx
function NumberList({ numbers }) {
  return (
    <ul>
      {numbers.map((number) => (
        <li key={number.id}>{number.value}</li>
      ))}
    </ul>
  );
}
```

## 8. 表单处理

### 8.1 受控组件
```jsx
function Form() {
  const [value, setValue] = useState('');

  const handleChange = (event) => {
    setValue(event.target.value);
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    console.log('Submitted:', value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" value={value} onChange={handleChange} />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### 8.2 非受控组件
```jsx
function UncontrolledForm() {
  const inputRef = useRef(null);

  const handleSubmit = (event) => {
    event.preventDefault();
    console.log('Value:', inputRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" ref={inputRef} />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## 9. 组件间通信

### 9.1 父传子 (Props)
```jsx
function Parent() {
  return <Child name="Alice" age={25} />;
}

function Child({ name, age }) {
  return <div>{name} is {age} years old</div>;
}
```

### 9.2 子传父 (回调函数)
```jsx
function Parent() {
  const handleChildEvent = (data) => {
    console.log('Data from child:', data);
  };

  return <Child onEvent={handleChildEvent} />;
}

function Child({ onEvent }) {
  const sendData = () => {
    onEvent({ message: 'Hello from child!' });
  };

  return <button onClick={sendData}>Send Data</button>;
}
```

## 10. 生命周期（类组件）

```jsx
class LifecycleDemo extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  componentDidMount() {
    console.log('组件已挂载');
  }

  componentDidUpdate(prevProps, prevState) {
    console.log('组件已更新');
  }

  componentWillUnmount() {
    console.log('组件即将卸载');
  }

  render() {
    return <div>Count: {this.state.count}</div>;
  }
}
```

## 11. 性能优化

### 11.1 React.memo
```jsx
const MemoizedComponent = React.memo(function MyComponent(props) {
  /* 仅当props改变时重新渲染 */
});
```

### 11.2 useMemo & useCallback
- 避免不必要的计算
- 避免不必要的重新渲染

### 11.3 代码分割
```jsx
const OtherComponent = React.lazy(() => import('./OtherComponent'));

function MyComponent() {
  return (
    <React.Suspense fallback={<div>Loading...</div>}>
      <OtherComponent />
    </React.Suspense>
  );
}
```

## 12. Hook 使用规则

1. **只在最顶层使用 Hook**
   - 不要在循环、条件或嵌套函数中调用 Hook
   
2. **只在 React 函数中调用 Hook**
   - 在 React 函数组件中调用
   - 在自定义 Hook 中调用

## 13. 自定义 Hook

```jsx
function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  const setValue = (value) => {
    try {
      const valueToStore = value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.log(error);
    }
  };

  return [storedValue, setValue];
}

// 使用自定义 Hook
function MyComponent() {
  const [name, setName] = useLocalStorage('name', 'John');
  return <input value={name} onChange={e => setName(e.target.value)} />;
}
```

## 14. 常用 API

### 14.1 createContext - 创建上下文
### 14.2 forwardRef - 转发ref
### 14.3 memo - 记忆组件
### 14.4 lazy & Suspense - 懒加载

## 15. 最佳实践

1. **组件设计**
   - 单一职责原则
   - 组合优于继承
   - 保持组件小巧

2. **状态管理**
   - 状态尽量靠近使用它的组件
   - 使用不可变数据

3. **性能优化**
   - 避免在渲染中创建新对象/函数
   - 合理使用 memoization

4. **代码组织**
   - 按功能组织文件
   - 统一命名规范

## 16. 学习资源

- [React 官方中文文档](https://zh-hans.react.dev/)
- [React 内置 Hook 文档](https://zh-hans.react.dev/reference/react/hooks)
- [Hook 使用规则](https://zh-hans.react.dev/reference/rules/rules-of-hooks)
- [React 调用组件和 Hook 规则](https://zh-hans.react.dev/reference/rules/react-calls-components-and-hooks)

---

*此文档基于 React 官方文档整理，适用于 React 开发学习和参考。*

**最后更新日期：2026-04-07**