React中的箭头函数
When teaching someone about React, I explain JavaScript arrow functions pretty early. They are one of JavaScript’s language additions in ES6 which pushed JavaScript forward in functional programming.

在教关于React时，我很早就解释了JavaScript arrow functions。它们是ES6中JavaScript的语言添加之一，它推动了JavaScript在函数式编程中的发展。

// JavaScript ES5 function
function getGreeting() {
  return 'Welcome to JavaScript';
}

// JavaScript ES6 arrow function with body
const getGreeting = () => {
  return 'Welcome to JavaScript';
}

// JavaScript ES6 arrow function without body and implicit return
const getGreeting = () =>
  'Welcome to JavaScript';

JavaScript箭头函数通常用在React应用程序中，以保持代码简洁和可读。尝试从JavaScript ES5到ES6功能重构我的功能。在某些时候，当JavaScript ES5函数和JavaScript ES6函数之间的差异很明显时，我坚持使用JavaScript ES6的方式来实现箭头函数。但是，我总是看到React新手的太多不同的语法可能会让人不知所措。因此，我尝试在使用它们在React中全部使用之前，使JavaScript函数的不同特性变得清晰。在以下部分中，您将了解如何在React中常用JavaScript箭头函数。

作为React中的组件的function
React使用不同的编程范例，因为JavaScript是一种多方面的编程语言。在面向对象编程的时候，React的类组件是利用JavaScript类这一种方式（React组件API的继承，类方法和类属性，如this.state）。另一方面，React（及其生态系统）中使用了很多的函数式编程的概念。例如，React的功能无状态组件是另一种在React中定义组件的方法。在React无状态组件就引发了一个新的思考：组件如何像函数一样使用？

function (props) {
  return view;
}

它是一个接收输入（例如props）并返回显示的HTML元素（视图）的函数（函数）。它不需要管理任何状态（无状态），也不需要了解任何方法（类方法，生命周期方法）。该函数只需要使用React组件中render（）方法的呈现机制。那是在引入无状态组件的时候。

function Greeting(props) {
  return <h1>{props.greeting}</h1>;
}

无状态组件是在React中定义组件的首选方法。它们具有较少的样板，降低了复杂性，并且比React类组件更易于维护。但是，就目前而言，两者都有自己存在的意义。

以前，文章提到了JavaScript箭头函数以及它们如何改进您的React代码。让我们将这些函数应用于您的无状态组件。 来看看Greeting组分别使用ES5和ES6不同的写法：

// JavaScript ES5 function
function Greeting(props) {
  return <h1>{props.greeting}</h1>;
}

// JavaScript ES6 arrow function
const Greeting = (props) => {
  return <h1>{props.greeting}</h1>;
}

// JavaScript ES6 arrow function without body and implicit return
const Greeting = (props) =>
  <h1>{props.greeting}</h1>

JavaScript箭头函数是在React中保持无状态组件简洁的好方法。当更多的时候没有计算，因此可以省略函数体和return语句。

React类组件语法
React定义组件的方式随着时间的推移而演变。在早期阶段，React.createClass（）方法是创建React类组件的默认方式。如今，它已不再使用，因为随着JavaScript ES6的兴起，更多的是使用ES6的方法来创建React类组件。

然而，JavaScript不断发展，因此JavaScript爱好者一直在寻找新的做事方式。这就是为什么你会经常发现React类组件的不同语法。使用状态和类方法定义React类组件的一种方法如下：

class Counter extends Component {
  constructor(props) {
    super(props);

    this.state = {
      counter: 0,
    };

    this.onIncrement = this.onIncrement.bind(this);
    this.onDecrement = this.onDecrement.bind(this);
  }

  onIncrement() {
    this.setState(state => ({ counter: state.counter + 1 }));
  }

  onDecrement() {
    this.setState(state => ({ counter: state.counter - 1 }));
  }

  render() {
    return (
      <div>
        <p>{this.state.counter}</p>

        <button onClick={this.onIncrement} type="button">Increment</button>
        <button onClick={this.onDecrement} type="button">Decrement</button>
      </div>
    );
  }
}

但是，当实现大量的React类组件时，构造函数中的class方法的绑定 以及首先具有构造函数变为繁琐的实现细节。幸运的是，有一个简短的语法来摆脱这两个烦恼：

class Counter extends Component {
  state = {
    counter: 0,
  };

  onIncrement = () => {
    this.setState(state => ({ counter: state.counter + 1 }));
  }

  onDecrement = () => {
    this.setState(state => ({ counter: state.counter - 1 }));
  }

  render() {
    return (
      <div>
        <p>{this.state.counter}</p>

        <button onClick={this.onIncrement} type="button">Increment</button>
        <button onClick={this.onDecrement} type="button">Decrement</button>
      </div>
    );
  }
}

通过使用JavaScript箭头函数，您可以自动绑定类方法，而无需在构造函数中绑定它们。通过将状态直接定义为类属性，也可以在不使用props时省略构造函数。 （注意：请注意，类属性 尚未使用JavaScript语言。）因此，您可以说这种定义React类组件的方式比其他版本更简洁。