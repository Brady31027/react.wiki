React中的var，let和const
使用var，let和const的不同变量声明对于React的新手来说可能会造成混淆，即使它们不是React特定的。也许是因为当React变得流行时引入了JavaScript ES6。总的来说，我尝试在我的工作室中尽早介绍let和const。它只是从在React组件中与const交换var开始：

import React, { Component } from 'react';

class App extends Component {
  render() {
    const users = [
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

然后我给出了使用哪个变量声明的经验法则：

（1）不要使用var，因为let和const更具体
（2）默认为const，因为它不能重新分配或重新声明
（3）重新赋值变量时使用let
虽然let通常用于for循环来递增迭代器，但const通常用于保持JavaScript变量不变。尽管在使用const时可以更改对象和数组的内部属性，但变量声明显示了保持变量不变的意图。