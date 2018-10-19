React中的解构和传播运算符
JavaScript中引入的另一种语言特性称为解构。通常情况下，您必须从您state或组件中的props访问大量属性。您可以在JavaScript中使用解构赋值，而不是逐个将它们分配给变量。

// no destructuring
const users = this.state.users;
const counter = this.state.counter;

// destructuring
const { users, counter } = this.state;

这对功能无状态组件特别有用，因为它们总是在函数签名中接收props对象。通常，您不会使用道具而是使用道具，因此您可以对功能签名中已有的内容进行解构。

// no destructuring
function Greeting(props) {
  return <h1>{props.greeting}</h1>;
}

// destructuring
function Greeting({ greeting }) {
  return <h1>{greeting}</h1>;
}

解构也适用于JavaScript数组。另一个很棒的特征是其余的解构。它通常用于拆分对象的一部分，但将剩余属性保留在另一个对象中。

// rest destructuring
const { users, ...rest } = this.state;

之后，可以使用用户进行渲染，例如在React组件中，而在其他地方使用剩余的状态。这就是JavaScript扩展运算符 用于将其余对象转发到下一个组件的位置。在下一节中，您将看到此运算符的运行情况。