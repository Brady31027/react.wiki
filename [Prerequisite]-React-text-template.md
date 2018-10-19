React中的模板文字
模板文字是JavaScript ES6附带的另一种JavaScript语言特定功能。值得一提的是，因为当JavaScript和React的新手看到它们时，它们也会让人感到困惑。以下是你正在用的连接字符串的语法：

function getGreeting(what) {
  return 'Welcome to ' + what;
}

const greeting = getGreeting('JavaScript');
console.log(greeting);
// Welcome to JavaScript

模板文字可以用于相同的文字文字，称为字符串插值：

function getGreeting(what) {
  return Welcome to ${what};
}

您只需使用` `和${}表示法来插入JavaScript原语。但是，字符串文字不仅用于字符串插值，还用于JavaScript中的多行字符串：

function getGreeting(what) {
  return 
    Welcome
    to
    ${what}
  ;
}

基本上，这就是如何在多行上格式化更大的文本块。最近在JavaScript中引入了GraphQL也可以看出它 。