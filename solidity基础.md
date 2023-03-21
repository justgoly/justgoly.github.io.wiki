# solidity基础
## solidity源文件布局
### SPDX许可证标识符
如果智能合约的源代码可用，则可以更好地建立对智能合约的信任。由于源代码的提供总是涉及到版权方面的法律问题，所以Solidity编译器鼓励使用机器可读的 [SPDX license identifiers] 每个源文件都应以注释开头，说明其许可证
如果不想指定许可证或源代码不是开源的，请使用特殊值 UNLICENSED
## 编译指示
这个 pragma 关键字用于启用某些编译器功能或检查。杂注指令始终是源文件的本地指令，因此如果要在整个项目中启用杂注，则必须将杂注添加到所有文件。如果你import另一个文件中，该文件中的杂注执行以下操作 not 自动应用于导入文件。
### 版本pragma
源文件可以（也应该）使用版本杂注进行注释，以拒绝使用将来可能引入不兼容更改的编译器版本进行编译。我们试图将这些限制保持在绝对的最低限度，并以一种方式引入它们，即语义的改变也需要语法的改变，但这并不总是可能的。
例如：pragma版本的用法如下： pragma solidity ^0.5.2;
具有上述行的源文件不使用0.5.2版之前的编译器编译，也不适用于从0.6.0版开始的编译器（第二个条件是通过使用 ^ ). 因为在版本之前不会有突破性的变化 0.6.0 ，可以确保代码按预期方式编译。
## 导入其他源文件
### 语法和语义
Solidity支持导入语句，以帮助模块化与JavaScript中类似的代码（从ES6开始）。但是，solidity不支持 [default export]
* 1.通过文件夹相对位置进行导入
* ```import "./xxx.sol"```
* 2.通过源文件网址导入网上的合约
* ```import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";```
* 3.通过npm的目录导入
* ```import '@openzeppelin/contracts/access/xxx.sol'```
* 4.通过全局符号导入特定的合约
* ```import {xx}"./xxx.sol"   //也可对合约进行重命名和导入多个合约如： import {xx as xxx, xx}"./xxx.sol"```

有时候编译器要求我们显式地声明到底是值传递（memory）还是引用传递（storage）。函数的参数及返回值都是memory类型传递，函数体内部根据需要可以使用storage传递或memory传递