React中的库
React只是应用程序的视图层。 React提供了一些内部状态管理，但除此之外，它只是一个为您的浏览器呈现HTML的组件库。其他所有内容都可以从API（例如浏览器API，DOM API），JavaScript功能或外部库中添加。选择合适的库来补充React应用程序并不总是很简单，但是一旦您对不同的选项有了很好的概述，就可以选择最适合您的技术堆栈的库。

例如，可以使用本机fetch API在React中获取数据：

import React, { Component } from 'react';

class App extends Component {
  state = {
    data: null,
  };

  componentDidMount() {
    fetch('https://api.mydomain.com')
      .then(response => response.json())
      .then(data => this.setState({ data }));
  }

  render() {
    ...
  }
}

export default App;

但是你可以使用另一个库来获取React中的数据。 Axios是React应用程序的一个流行选择：

import React, { Component } from 'react';
import axios from 'axios';

class App extends Component {
  state = {
    data: null,
  };

  componentDidMount() {
    axios.get('https://api.mydomain.com')
      .then(data => this.setState({ data }));
  }

  render() {
    ...
  }
}

export default App;

因此，一旦您了解了需要解决的问题，React广泛而创新的生态系统应该为您提供大量解决方案 。这又不是关于React，而是了解所有可用于补充应用程序的不同JavaScript库。