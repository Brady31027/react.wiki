JavaScript比React更重要
总之，有很多JavaScript可以在React中使用。虽然React只有一个API表面区域，但开发人员必须习惯JavaScript提供的所有功能。这句话并非没有任何理由：“成为React开发人员会让你成为更好的JavaScript开发人员”。让我们通过重构更高阶的组件来回顾一下React中JavaScript的一些学习方面。

function withLoading(Component) {
  return class WithLoading extends {
    render() {
      const { isLoading, ...props } = this.props;

      if (isLoading) {
        return <p>Loading</p>;
      }

      return <Component { ...props } />;
    }
  }
  };
}

当isLoading prop设置为true时，此高阶组件仅用于显示条件加载指示符。否则它呈现输入组件。您已经可以看到（休息）解构和传播运算符。后者可以在渲染的Component中看到，因为props对象的所有剩余属性都传递给Component。

使高阶组件更简洁的第一步是将返回的React类组件重构为功能无状态组件：

function withLoading(Component) {
  return function ({ isLoading, ...props }) {
    if (isLoading) {
      return <p>Loading</p>;
    }

    return <Component { ...props } />;
  };
}

您可以看到其余的解构也可以在函数的签名中使用。接下来，使用JavaScript ES6箭头函数使高阶组件更简洁：

const withLoading = Component => ({ isLoading, ...props }) => {
  if (isLoading) {
    return <p>Loading</p>;
  }

  return <Component { ...props } />;
}

添加三元运算符可将函数体缩短为一行代码。因此可以省略函数体，并且可以省略return语句。

const withLoading = Component => ({ isLoading, ...props }) =>
  isLoading
    ? <p>Loading</p>
    : <Component { ...props } />

如您所见，高阶组件使用各种JavaScript而不是React相关技术：箭头函数，高阶函数，三元运算符，解构和扩展运算符。这就是如何在React应用程序中使用JavaScript的功能。

人们经常说学习React的学习曲线很陡峭。但是，只有将React留在等式中并将所有JavaScript排除在外。当其他Web框架正在执行时，React不会在顶部添加任何外部抽象层。相反，你必须使用JavaScript。因此，磨练您的JavaScript技能，您将成为一个伟大的React开发人员。