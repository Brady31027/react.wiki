React中的高阶函数
高阶函数是一个很好的编程概念，特别是在转向函数式编程时。在React中，了解这类函数是完全有意义的，因为在某些时候你必须处理高阶组件，这些组件在首先了解高阶函数时可以得到最好的解释。

可以在早期的React中展示高阶函数，而不会引入更高阶的组件。例如，假设可以根据输入字段的值过滤呈现的用户列表。

import React, { Component } from 'react';

class App extends Component {
  state = {
    query: '',
  };

  onChange = event => {
    this.setState({ query: event.target.value });
  }

  render() {
    const users = [
      { name: 'Robin' },
      { name: 'Markus' },
    ];

    return (
      <div>
        <ul>
          {users
            .filter(user => this.state.query === user.name)
            .map(user => <li>{user.name}</li>)
          }
        </ul>

        <input
          type="text"
          onChange={this.onChange}
        />
      </div>
    );
  }
}

export default App;

并不总是希望提取函数，因为它可以增加不必要的复杂性，但另一方面，它可以为JavaScript带来有益的学习效果。此外，通过提取函数，您可以将其与React组件隔离开来进行测试。因此，让我们使用提供给内置过滤器功能的功能来展示它。

import React, { Component } from 'react';

function doFilter(user) {
  return this.state.query === user.name;
}

class App extends Component {
  ...

  render() {
    const users = [
      { name: 'Robin' },
      { name: 'Markus' },
    ];

    return (
      <div>
        <ul>
          {users
            .filter(doFilter)
            .map(user => <li>{user.name}</li>)
          }
        </ul>

        <input
          type="text"
          onChange={this.onChange}
        />
      </div>
    );
  }
}

export default App;

之前的实现不起作用，因为doFilter（）函数需要从状态知道查询属性。因此，您可以通过将其包含在另一个导致更高阶函数的函数中来将其传递给函数。

import React, { Component } from 'react';

function doFilter(query) {
  return function (user) {
    return this.state.query === user.name;
  }
}

class App extends Component {
  ...

  render() {
    const users = [
      { name: 'Robin' },
      { name: 'Markus' },
    ];

    return (
      <div>
        <ul>
          {users
            .filter(doFilter(this.state.query))
            .map(user => <li>{user.name}</li>)
          }
        </ul>

        <input
          type="text"
          onChange={this.onChange}
        />
      </div>
    );
  }
}

export default App;

基本上，高阶函数是返回函数的函数。通过使用JavaScript ES6箭头函数，您可以使更高阶的函数更简洁。此外，这种速记版本使得将功能组合成功能更具吸引力。

const doFilter = query => user =>
  this.state.query === user.name;

现在可以从文件中导出doFilter（）函数，并将其作为纯（高阶）函数单独测试。在了解了高阶函数之后，建立了所有基础知识，以便更多地了解React的高阶组件。

将这些函数提取到React组件之外的（高阶）函数中也可以有利于单独测试React的本地状态管理。

export const doIncrement = state =>
  ({ counter: state.counter + 1 });

export const doDecrement = state =>
  ({ counter: state.counter - 1 });

class Counter extends Component {
  state = {
    counter: 0,
  };

  onIncrement = () => {
    this.setState(doIncrement);
  }

  onDecrement = () => {
    this.setState(doDecrement);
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

围绕代码库移动函数是了解在JavaScript中使用函数作为拳头类公民的好处的好方法。将代码移向函数式编程时，它非常强大。