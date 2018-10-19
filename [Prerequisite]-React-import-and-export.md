React中的Import 和 Export语句
幸运的是，JavaScript社区确定了使用JavaScript ES6的import 和 export。

但是，对于React和JavaScript ES6来说，这些导入和导出语句只是另一个需要在开始使用第一个React应用程序时需要解释的主题。很早就有了CSS，SVG或其他JavaScript文件的第一次导入。 create-react-app项目已经从那些import语句开始：

import React, { Component } from 'react';
import logo from './logo.svg';
import './App.css';

class App extends Component {
  render() {
    return (
      <div>
        <header>
          <img src alt="logo" />
          <h1>Welcome to React</h1>
        </header>
        <p>
          To get started, edit <code>src/App.js</code> and save to reload.
        </p>
      </div>
    );
  }
}

export default App;

这对初学者项目来说非常棒，因为它为您提供了一个全面的体验，可以导入和导出其他文件。 App组件也会在 src/index.js文件中导入。但是，在React中执行第一步时，我会尝试在开始时避免这些导入。相反，我尝试专注于JSX和React组件。只有在将另一个文件中的第一个React组件或JavaScript函数分离时才会引入导入和导出语句。

那么这些导入和导出语句如何工作呢？假设您要在一个文件中导出以下变量：

const firstname = 'Robin';
const lastname = 'Wieruch';

export { firstname, lastname };

然后，您可以使用第一个文件的相对路径将它们导入到另一个文件中：

import { firstname, lastname } from './file1.js';

console.log(firstname);
// output: Robin

因此，它不一定是关于 importing/exporting 组件或函数，而是关于共享可分配给变量的所有东西（省略CSS或SVG导入/导出，但只谈JS）。您还可以将另一个文件中的所有导出变量作为一个对象导入：

import * as person from './file1.js';

console.log(person.firstname);
// output: Robin

importing可以有别名。您可能会从具有相同命名导出的多个文件中导入功能。这就是你可以使用别名的原因：

import { firstname as username } from './file1.js';

console.log(username);
// output: Robin

以前的所有案例都被命名为进口和出口。但是也存在默认声明。它可以用于一些用例：

导出和导入单个功能
突出显示模块的导出API的主要功能
具有后备导入功能
const robin = {
  firstname: 'Robin',
  lastname: 'Wieruch',
};

export default robin;

您可以省略导入的大括号以导入默认导出：

import developer from './file1.js';

console.log(developer);
// output: { firstname: 'Robin', lastname: 'Wieruch' }

此外，导入名称可能与导出的默认名称不同。您还可以将它与命名的export和import语句一起使用：

const firstname = 'Robin';
const lastname = 'Wieruch';

const person = {
  firstname,
  lastname,
};

export {
  firstname,
  lastname,
};

export default person;

并在另一个文件中导入默认导出或命名导出：

import developer, { firstname, lastname } from './file1.js';

console.log(developer);
// output: { firstname: 'Robin', lastname: 'Wieruch' }
console.log(firstname, lastname);
// output: Robin Wieruch

您还可以节省额外的行并直接为命名导出导出变量：

export const firstname = 'Robin';
export const lastname = 'Wieruch';

这些是ES6模块的主要功能。它们可以帮助您组织代码，维护代码和设计可重用的模块API。您还可以导出和导入功能以测试它们。