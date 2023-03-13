# Geth
Geth是Go Ethereum开源项目的简称，它是使用Go语言编写且实现了Ethereum（以太坊）协议的客户端软件，也是目前用户最多，使用最广泛的客户端。
Geth的作用：Geth是以太坊协议的具体落地实现，通过Geth，你可以实现以太坊的各种功能,如账户的新建编辑删除，开启挖矿，ether币的转移，[智能合约]的部署和执行等等
# Geth安装
## 一.下载安装
windows进入官网直接下载，官网：https://geth.ethereum.org/
建议下载Geth&Tools。直接下载exe，windows不相信它。
![image](https://user-images.githubusercontent.com/114210154/224541945-f8026f3b-a22a-4c26-bc76-1bcb3273e5ed.png)

![image](https://user-images.githubusercontent.com/114210154/224541507-97b85ddd-bbb4-4e25-805d-4cea0f17fa8a.png)

建议下载1.11之前的版本比如1.10，因为在geth的1.11.*版本上，它删除了个人API；无法执行personal相关的命令
会报出“ReferenceError:personal is not defined”等错误
如下：

![image](https://user-images.githubusercontent.com/114210154/224541839-abc75c87-3415-49dc-a858-a26c24617657.png)

## 二.配置环境变量
![image](https://user-images.githubusercontent.com/114210154/224542118-4e6c68f0-2a1c-4b10-bba6-f5c5d8d953aa.png)

启动cmd检测是否安装成功
`
geth version
`
![image](https://user-images.githubusercontent.com/114210154/224542202-dab053b3-88ba-403e-ae38-44c3d84afae5.png)

## 三.搭建Geth私有链
### 1.创建创世块文件
新建genesis.json文件，放在所安装geth的根目录下
```
{
  "config": {
    "chainId": 18,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip150Hash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "eip155Block": 0,
    "eip158Block": 0,
    "byzantiumBlock": 0,
    "constantinopleBlock": 0,
    "petersburgBlock": 0,
    "istanbulBlock": 0,
    "ethash": {}
  },
  "nonce": "0x0",
  "timestamp": "0x5ddf8f3e",
  "extraData": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": "0x47b760",
  "difficulty": "0x00002",
  "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x0000000000000000000000000000000000000000",
  "alloc": { },
  "number": "0x0",
  "gasUsed": "0x0",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000"
}
```
### 2.初始化创世块
要创建使用此创世块的区块链节点，首先使用geth init导入并设置新链的规范创世块。这需要将路径genesis.json作为参数传递。在命令行输入以下任意一个命令执行，当log信息中显示了Successfully wrote genesis state，说明geth初始化完成。

`
geth init --datadir xxx genesis.json   //"xxx"是指定数据存放的目录，例如data
geth init --datadir data genesis.json
`

如果用cmd直接输入命令会报错

![image](https://user-images.githubusercontent.com/114210154/224542720-38f510c6-0699-42c7-a519-0b2ea5a8d7b1.png)

换到geth所在文件夹后输入还是会报错

![image](https://user-images.githubusercontent.com/114210154/224542696-0af2625b-1288-4b5e-a4ea-5c58afd9a6d1.png)

所以建议以管理员身份运行Windows PowerShell，右键点击开始

![image](https://user-images.githubusercontent.com/114210154/224542958-f766da2c-9ad2-423d-b48f-23f8038172cc.png)

![image](https://user-images.githubusercontent.com/114210154/224543304-4108f8c0-8584-41a3-bd95-5de88ff01f8f.png)
### 3.启动私有节点
初始化完成后，创世区块已经产生，启动私有节点就可以对其进行操作。当界面显示Welcome to the Geth JavaScript console!就成功进入了。

`
geth --datadir "data" --networkid 18 --port 30303 --http --http.api "eth,net,web3,miner,admin" --http.addr "localhost" --http.port 8546 console --nodiscover 2>data.log
`
* --networkid后面跟数字，表示指定这个私有链的网络id。以太坊公网的网络id是1，为了不与公有链网络冲突，运行私有链节点的时候要指定自己的网络id并且不能为1；
* networkid与chainid一致
* --nodiscover是让控制台启动以后不去同步节点；
* --2>data.log就是将日志信息输出到当前目录下的data.log的文件里；


## 四.账户交易
### 1.创建账户
使用personal对象，在客户端创建一个账户

`
personal.newAccount("xxx")    //新建账户
eth.accounts    //查询当前节点下所有账户
`

![image](https://user-images.githubusercontent.com/114210154/224544026-29a98e49-063c-43f9-8b57-d5563c017528.png)

### 2.挖矿操作
输入以下命令进行挖矿操作。start中的参数X代表用于挖矿的线程数量，空值默认为全部。该命令将自动执行挖矿程序。

`
开始挖矿：miner.start()或者miner.start（X）
确认挖矿状态：eth.mining
停止挖矿：miner.stop()
设置挖矿账户miner.setEtherbase(account[?])
`

![image](https://user-images.githubusercontent.com/114210154/224544270-5eadfa06-37b1-4fa2-846a-0e680fc656c6.png)

### 3.查看区块和奖励
`
eth.getBalance(eth.accounts[0])//这里的accounts[]指定查询余额的账户
`

![image](https://user-images.githubusercontent.com/114210154/224544413-8d266fb7-f04e-4b73-9ab2-06341581e257.png)

# Geth连接Remix
## 一，选择环境
![image](https://user-images.githubusercontent.com/114210154/224764120-3621a449-b0d4-4a8d-a403-843fde583681.png)

![image](https://user-images.githubusercontent.com/114210154/224764316-99f7a207-6da9-4537-be69-f77c772ec0f8.png)

如果直接连接可能失败

![image](https://user-images.githubusercontent.com/114210154/224764636-b757a60d-2b6d-49b3-968a-9ca6b84a5762.png)

**建议通过MateMask连接Geth的私链**
## 二，在MateMask上创建本地网络
![0V_S D5B}XRWEG0I$U1VJ{G](https://user-images.githubusercontent.com/114210154/224768988-dfdc0b3b-85cc-44b3-9468-496c42022827.png)

![76}@7FC6Z6KAFKLK {O~G_D](https://user-images.githubusercontent.com/114210154/224769032-e93649ec-d1fb-4204-87a9-e2415b9c5f46.png)

## 三，将Geth上的本地账号导入到MateMask上
1.首先按照之前的方法，启动私链进入控制台

`
personal.accounts  //获取本地账户，如果没有就按前面的方法创建
`

2.进入MateMask中，点击头像--》点击导入账户

![image](https://user-images.githubusercontent.com/114210154/224770596-2aef1ca7-9bd8-4278-9ab6-166387722693.png)

3.选择json文件导入，然后选择geth所在文件的data文件的keystore的账号文件，输入账号密码即可，等待一段时间后即可导入。

![image](https://user-images.githubusercontent.com/114210154/224772063-6c879d38-10c8-444e-8102-5bb7dd585169.png)

![image](https://user-images.githubusercontent.com/114210154/224773139-6515156b-731a-410d-9318-7d6a9caee3f3.png)

完成上述步骤，还不能部署合约

4.解锁账户，部署合约

导入账户后首先要解锁账户

`
personal.unlockAccount()  //解锁账户
`

使用新版的Geth调用上述命令时会报：GoError: Error: account unlock with HTTP access is forbidden at web3.js:6347:37(47)

![image](https://user-images.githubusercontent.com/114210154/224774441-b6e305d3-8253-4b04-aee6-f4e285458a06.png)

所以在启动私链的时候，在命令行中加入` --allow-insecure-unlock`
**例如：**

```
geth --datadir "data" --networkid 18 --port 30303 --http --http.api "eth,net,web3,miner,admin" --http.addr "localhost" --http.port 8545 --allow-insecure-unlock console --nodiscover 2>data.log
```

![image](https://user-images.githubusercontent.com/114210154/224775281-8ca0288a-2f71-4ed1-82b3-6fcabc784299.png)


如此就算成功，然后就可以开始部署智慧合约了！

**最后，区块链内的每次合约执行都是一个交易，这个交易需要挖矿才能打包到区块中，打包区块中代表交易执行成功**

`
miner.start(1)  //使用一个线程挖矿
`

开始挖矿后一段时间后，合约就能被部署到私链上

![image](https://user-images.githubusercontent.com/114210154/224777538-7efdb5da-c265-4a6c-bdc4-4d518aa26d52.png)

如此即为合约部署成功



