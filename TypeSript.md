## Basics
TypeScript is a statically typed superset of JavaScript that compiles to plain JavaScript. Here are some basics of TypeScript:

_**1. Static Typing:**_<br>
TypeScript introduces static typing to JavaScript, allowing developers to define types for variables, function parameters, return types, and more. This helps catch errors during development and provides better tooling support, such as code editors offering auto-completion and type-checking.

_**2. Syntax Similarity to JavaScript:**_<br> 
TypeScript's syntax is largely similar to JavaScript, making it easy for developers familiar with JavaScript to pick up TypeScript quickly.

_**3. Type Annotations:**_<br>
TypeScript allows developers to annotate variables, function parameters, and return types with types.<br>
For example:
```tsx
let num: number = 5;
function add(x: number, y: number): number {
    return x + y;
}
```

_**4. Interfaces:**_<br>
TypeScript provides a way to define custom data types using interfaces. Interfaces define the structure of an object, specifying which properties and methods it should have.<br>
For example:
```tsx
interface Person {
    name: string;
    age: number;
}

function greet(person: Person) {
    return `Hello, ${person.name}!`;
}
```

_**5. Classes:**_<br>
TypeScript supports object-oriented programming concepts such as classes, inheritance, and access modifiers.<br>
Here's an example of a class in TypeScript:
```tsx
class Animal {
    name: string;
    
    constructor(name: string) {
        this.name = name;
    }
    
    speak() {
        console.log(`${this.name} makes a noise.`);
    }
}

const dog = new Animal('Dog');
dog.speak(); // Output: Dog makes a noise.
```

_**6. Enums:**_<br>
Enums allow developers to define a set of named constants.<br>
For example:
```tsx
enum Color {
    Red,
    Green,
    Blue,
}

let c: Color = Color.Green;
console.log(c); // Output: 1
```

_**7. Generics:**_<br>
TypeScript supports generics, allowing developers to write reusable code components that work with a variety of data types.<br>
For example:
```tsx
function identity<T>(arg: T): T {
    return arg;
}

let output = identity<string>("hello");
```
These are just some of the basics of TypeScript. TypeScript offers many more features and capabilities for building robust and scalable JavaScript applications.

## React with TypeScript

Using TypeScript instead of JavaScript in React offers several benefits:

_**1. Static Typing:**_<br>
TypeScript provides static typing, allowing you to define types for variables, props, and state. This helps catch type-related errors during development and improves code robustness.

_**2. Enhanced IDE Support:**_<br>
TypeScript enhances developer experience by providing better IDE support. Features like code auto-completion, type checking, and refactoring tools are more effective in TypeScript compared to plain JavaScript.

_**3. Improved Code Quality:**_<br>
With static typing, TypeScript helps enforce stricter type rules, leading to better code quality. It reduces the likelihood of runtime errors and makes code easier to understand and maintain.

_**4. Early Error Detection:**_<br>
TypeScript performs type checking at compile time, which allows developers to catch errors early in the development process. This reduces the debugging effort and ensures more reliable code.

_**5. Code Documentation:**_<br>
TypeScript allows developers to document code more effectively by providing type annotations. This makes it easier for other developers to understand the codebase and its API.

_**6. Ecosystem Integration:**_<br>
TypeScript has strong support within the React ecosystem. Many popular libraries and frameworks in the React ecosystem provide TypeScript typings, making it easier to integrate TypeScript into your React projects.

_**7. Easy Migration:**_<br>
TypeScript is a superset of JavaScript, which means you can gradually migrate your existing JavaScript codebase to TypeScript. You can start by adding type annotations to existing code and gradually refactor it to take full advantage of TypeScript's features.

Overall, using TypeScript with React can lead to improved developer productivity, code quality, and maintainability of React applications.

### Example
Here's an equivalent functional component written in JavaScript and TypeScript:<br>
_JavaScript example:_
```jsx
import React from "react";

const Todos = (props) => {
  return (
    <ul>
        {props.items.map((item) => (
            <li key={item}>{item}</li>
        ))}
    </ul>
  );
}

export default Todos;
```
_TypeScript example:_
```tsx
import React from "react";

const Todos: React.FC<{items: string[]}> = (props) => {
  return (
    <ul>
        {props.items.map((item) => (
            <li key={item}>{item}</li>
        ))}
    </ul>
  );
}

export default Todos;
```
Now, let's explain the differences between the TypeScript version and the JavaScript version:<br>

_**1. Type Annotations:**_<br>
In the TypeScript version, we have type annotations specified for the component props using TypeScript syntax. We define that the `items` prop is an array of strings. In the JavaScript version, there are no type annotations.

_**2. React.FC Type:**_<br>
In the TypeScript version, we use `React.FC` (Function Component) type to define the type of the functional component. Inside angle brackets (`< >`), we specify the type of props the component is expecting (`{items: string[]}`). This enforces type checking for the component props. In the JavaScript version, we don't have any such type annotations.

_**3. Type Inference:**_<br>
TypeScript provides type inference, which means that even if you don't explicitly specify types, TypeScript can often infer them based on the context. In the JavaScript version, there's no explicit typing, so everything is inferred by JavaScript at runtime.

_**4. Development Experience:**_<br>
Using TypeScript provides better development experience due to features like type checking, code auto-completion, and error detection at compile-time. This can lead to fewer runtime errors and easier maintenance of the codebase.

The usage of the `Todos` component in the `App` component remains the same whether you're using TypeScript (`.tsx`) or JavaScript (`.jsx`). The way you import and use components in your application does not change based on the file extension.

So whether you're using TypeScript (`.tsx`) or JavaScript (`.jsx`), your `App` component would look exactly the same:
```tsx
import React from 'react';
import Todos from './components/Todos';

function App() {
  return (
    <div>
      <Todos items={['Learn React', 'Learn TypeScript']} />
    </div>
  );
}

export default App;
```
