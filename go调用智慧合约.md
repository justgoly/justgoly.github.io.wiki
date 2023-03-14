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



