React中的Map, Reduce 和 Filter
为React新手教授JSX语法的最佳方法是什么？通常我首先在render（）方法中定义一个变量，并在返回块中将其用作HTML中的JavaScript。

import React, { Component } from 'react';

class App extends Component {
  render() {
    var greeting = 'Welcome to React';
    return (
      <div>
        <h1>{greeting}</h1>
      </div>
    );
  }
}

export default App;

您只需使用花括号来获取HTML格式的JavaScript。从渲染字符串到复杂对象并没有什么不同。

import React, { Component } from 'react';

class App extends Component {
  render() {
    var user = { name: 'Robin' };
    return (
      <div>
        <h1>{user.name}</h1>
      </div>
    );
  }
}

export default App;

通常接下来的问题是：如何呈现一个项目列表？在我看来，这是解释React最好的部分之一。没有特定于React的API，例如HTML标记上的自定义属性，使您可以在React中呈现多个项目。您可以使用纯JavaScript来迭代项目列表并返回每个项目的HTML。

import React, { Component } from 'react';

class App extends Component {
  render() {
    var users = [
      { name: 'Robin' },
      { name: 'Markus' },
    ];

    return (
      <ul>
        {users.map(function (user) {
          return <li>{user.name}</li>;
        })}
      </ul>
    );
  }
}

export default App;

之前使用过JavaScript箭头函数，你可以摆脱箭头函数体和return语句，使你的渲染输出更加简洁。

import React, { Component } from 'react';

class App extends Component {
  render() {
    var users = [
      { name: 'Robin' },
      { name: 'Markus' },
    ];

    return (
      <ul>
        {users.map(user => <li>{user.name}</li>)}
      </ul>
    );
  }
}

export default App;

很快，每个React开发人员都习惯了数组的内置JavaScript map（）方法。映射数组并返回每个项的渲染输出非常有意义。这同样适用于自定义的情况，其中filter（）或reduce（）更有意义，而不是为每个映射项呈现输出。

import React, { Component } from 'react';

class App extends Component {
  render() {
    var users = [
      { name: 'Robin', isDeveloper: true },
      { name: 'Markus', isDeveloper: false },
    ];

    return (
      <ul>
        {users
          .filter(user => user.isDeveloper)
          .map(user => <li>{user.name}</li>)
        }
      </ul>
    );
  }
}

export default App;

通常，这就是React开发人员如何习惯这些JavaScript内置函数，而不必使用React特定的API。它只是HTML中的JavaScript。