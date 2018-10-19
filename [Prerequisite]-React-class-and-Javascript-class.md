
定义React组件的一种方法是使用JavaScript类。为了理解JavaScript类，您可以花一些时间在没有React的情况下学习它们。

class Developer {
  constructor(firstname, lastname) {
    this.firstname = firstname;
    this.lastname = lastname;
  }

  getName() {
    return this.firstname + ' ' + this.lastname;
  }
}

var me = new Developer('Robin', 'Wieruch');

console.log(me.getName());

类描述了一个实体，该实体用作创建该实体实例的蓝图。一旦使用new语句创建了类的实例，就会调用该类的构造函数，该实例化该类的实例。因此，类可以具有通常位于其构造函数中的属性。此外，类方法（例如getName（））用于读取（或写入）实例的数据。类的实例在类中表示为此对象，但实例外部仅指定给JavaScript变量。

通常，类用于面向对象编程中的继承。它们在JavaScript中用于相同的，而extends语句可用于从另一个类继承一个类。具有extends语句的更专业的类继承了更通用类的所有功能，但可以向其添加其专用功能。

class Developer {
  constructor(firstname, lastname) {
    this.firstname = firstname;
    this.lastname = lastname;
  }

  getName() {
    return this.firstname + ' ' + this.lastname;
  }
}

class ReactDeveloper extends Developer {
  getJob() {
    return 'React Developer';
  }
}

var me = new ReactDeveloper('Robin', 'Wieruch');

console.log(me.getName());
console.log(me.getJob());

基本上，它只需要完全理解React类组件。 JavaScript类用于定义React组件，但正如您所看到的，React组件只是一个React组件，因为它继承了从React包导入的React Component类的所有功能。

import React, { Component } from 'react';

class App extends Component {
  render() {
    return (
      <div>
        <h1>Welcome to React</h1>
      </div>
    );
  }
}

export default App;

这就是为什么render（）方法在React类组件中是必需的：来自导入的React包的React组件指示您使用它在浏览器中显示某些内容。此外，如果不从React组件扩展，您将无法使用其他生命周期方法 （包括render（）方法）。例如，不存在componentDidMount（）生命周期方法，因为该组件将是vanilla JavaScript类的实例。并且不仅生命周期方法会消失，React的API方法（例如用于本地状态管理的this.setState（））也不可用。

但是，正如您所看到的，使用JavaScript类有利于使用您的专业行为扩展通用类。因此，您可以引入自己的类方法或属性。

import React, { Component } from 'react';

class App extends Component {
  getGreeting() {
    return 'Welcome to React';
  }

  render() {
    return (
      <div>
        <h1>{this.getGreeting()}</h1>
      </div>
    );
  }
}

export default App;

现在您知道为什么React使用JavaScript类来定义React类组件。当您需要访问React的API（生命周期方法，this.state和this.setState（））时，可以使用它们。在下文中，您将看到如何以不同的方式定义React组件，而不使用JavaScript类，因为您可能不需要始终使用类方法，生命周期方法和状态。

毕竟，JavaScript类欢迎使用React中的继承，这对于React来说不是一个理想的结果，因为React更喜欢组合而不是继承。因此，您应该为您的React组件扩展的唯一类应该是官方的React组件。