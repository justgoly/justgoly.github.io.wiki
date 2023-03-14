## 1.配置运行环境
1.下载abigen
如果下载geth的方式是Geth&Tools，那么在解压里的包里就用abiagen.exe，那么就只需要将其移动到你下载go的文件的bin文件下

![image](https://user-images.githubusercontent.com/114210154/224960463-deb60337-d72b-4680-862e-40d834405ce0.png)

![image](https://user-images.githubusercontent.com/114210154/224961226-e80194a5-e998-4d2e-b9c5-0009638a1916.png)

如果是其他下载方式也可以试试这个，但作者没试过不知道可行性。

![image](https://user-images.githubusercontent.com/114210154/224961791-faeda02e-b527-482e-a53b-869aa60faca5.png)

2.下载智慧合约的abi，并转为可以执行的go文件

智慧合约的abi文件可以在Remix上编译后下载，下载后保存为abi格式的文件
![image](https://user-images.githubusercontent.com/114210154/224962686-94c8de3d-3d78-42aa-91f1-0b5d3a6a97cb.png)

然后在保存该文件的目录下，启动控制台输入下面的命令将.abi转为.go文件
```
abigen --abi xx.abi --pkg packagename --type structname --out xx.go* 

```
* -- abi为要转换的abi文件
* -- Pkg指定输出文件的包名，也就是package名称
* -- type合约结构体的名称
* -- out指定输出go文件名称

3.导入go-ethereum包
go.mod会自动下载依赖文件（如果没有开启go.mod记得开启）
在控制台输入下面代码
```
go get -u github.com/ethereum/go-ethereum
```

## 2.开始调用智慧合约

万事具备，就可以开始调用智慧合约了

1.首先运行私链，用前面提到的方式，将智慧合约部署到私链上。

2.获取智慧合约的地址

![image](https://user-images.githubusercontent.com/114210154/224976848-3a14ffa2-4f9e-4b92-bd28-aa271f5814a4.png)

3.在abi转go的文件夹下，建go文件运行相关代码
```

package main

import (
	"fmt"
	"log"

	"github.com/ethereum/go-ethereum/common"
	"github.com/ethereum/go-ethereum/ethclient"
)

func main() {

	conn, err := ethclient.Dial("http://localhost:8545")
	if err != nil {
		log.Fatalf("Failed to connect!")
	}
	defer conn.Close()
	demoins, err := NewCalldemo(common.HexToAddress("0x6167AF9DCBEc14Ca01E34a0325788caBEeDB3aA0"), conn)  //里面的参数为合约地址
	if err != nil {
		log.Fatalf("Failed to NewCalldemo:%v", err)
	}
	val, _ := demoins.Geta(nil)
	fmt.Println(val)
}
```

下面是配套的智慧合约
```
//SPDX-License-Identifier:MIT
pragma solidity 0.8.7;
contract GoTest{
uint256 public a;
function store(uint256 b) public{
    a=b;
}
function geta() public view returns(uint256){
return a;

}
}
```
**两个main包的go文件放在一起无法调用相互的方法，运行时得run两个go文件如`go run test.go Gotest.go`**

不这样会报undefined的错误

![image](https://user-images.githubusercontent.com/114210154/224980734-c89e82f2-8762-40c4-a185-2f23926d254e.png)
