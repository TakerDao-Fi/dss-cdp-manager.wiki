

# TakerDao 用户开发文档



## 准备

理论上可以用web3和dai.js来和合约交互。因为urn用户操作只需要ds_proxy合约的简单的几个接口，这里用Web3来做示范。更多信息可参考：  
https://docs.makerdao.com/smart-contract-modules/proxy-module/proxy-actions-detailed-documentation



* DSS_PROXY_ACTION(DssProxyAction.sol): 提供了对仓位的所有操作，这个合约不能直接调用，需要通过 `ds_proxy.execute(address _target, bytes memory data)` 的接口进行调用。主要接口如下：

  * `open(address manager, bytes32 ilk, address usr) returns (uint cdp)`
    
    * 功能：开仓
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _ilk_: 抵押物标的名的bytes32编码，如 `bytes32("XT-A")`
      * _usr_: 用户对应的proxy地址
    * 返回值：
      * _cdp_: 16进制仓位Id。每个仓位对应唯一ID, 后面对此仓位的操作都需要此Id
    
    <br>
    
  * `lockETHAndDraw(address manager, address jug, address ethJoin, address daiJoin, uint cdp, uint wadD)`
    
    * 功能：抵押一定数量主币并兑换TAI
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _jug_: MCD_JUG合约地址，固定值
      * _ethJoin_: 抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
      * _daiJoin_: TAI稳定币的join合约，固定值：MCD_JOIN_DAI
      * _cdp_: 仓位Id
      * _wadD_: 需要兑换的TAI数量，带18位精度。
    * **Note**:
      1. 抵押的主币需要用 `msg.value` 传入。
      2. wadD的值不能小于最小兑换值。
    
    <br>
    
  * `safeLockETH(address manager, address ethJoin, uint cdp, address owner)`
    
    ```
    ABI-sign:0xead64729
    input-example:
    0x0000000000000000000000005d0d271153dbed0a74439b4a51327eb6611e37a10000000000000000000000000e29be0d831fbbc8843202f857260b54145c24620000000000000000000000000000000000000000000000000000000000000072000000000000000000000000000000000000000000000000000000060523400000000000000000000000000000000000000000000000000000000000000001000000000000000000000000fdd5041efff0060091f67cb6e847fabf591bf05e
    ```

    
    
    * 功能：抵押一定数量主币
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _ethJoin_: 抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
      * _cdp_: 仓位Id
      * _owner_: 用户对应的proxy地址
    
    <br>
    
  * `draw(address manager, address jug, address daiJoin, uint cdp, uint wad)`
    
    * 功能：兑换一定数量TAI
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _jug_: MCD_JUG合约地址，固定值
      * _daiJoin_: TAI稳定币的join合约，固定值：MCD_JOIN_DAI
      * _cdp_: 仓位Id
      * _wad_: 兑换TAI的数量
    
    <br>
    
  * `lockGemAndDraw(address manager, address jug, address gemJoin, address daiJoin, uint cdp, uint amtC,uint wadD, bool transferFrom`
    
    * 功能：抵押一定数量代币并兑换TAI
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _jug_: MCD_JUG合约地址，固定值
      * _gemJoin_: 抵押标的的合约地址，如 MCD_JOIN_USDT_A， MCD_JOIN_USDT_B 等
      * _daiJoin_: TAI稳定币的join合约，固定值：MCD_JOIN_DAI
      * _cdp_: 仓位Id
      * _amtC_: 抵押代币数量
      * _wadD_: 需要兑换的TAI数量，带18位精度。
      * _transferFrom_: 是否从代币合约获取，一般固定值 true
    * **Note**:
      1. 调用此接口需要先给代币合约授权，授权人为proxy地址
    
    <br>
    
  * `safeLockGem(address manager, address gemJoin, uint cdp, uint amt, bool transferFrom, address owner)`
    
    ```
    ABI-sign:0xead64729
    input-example:
    0x0000000000000000000000005d0d271153dbed0a74439b4a51327eb6611e37a10000000000000000000000000e29be0d831fbbc8843202f857260b54145c24620000000000000000000000000000000000000000000000000000000000000072000000000000000000000000000000000000000000000000000000060523400000000000000000000000000000000000000000000000000000000000000001000000000000000000000000fdd5041efff0060091f67cb6e847fabf591bf05e
    ```
    
    * 功能：抵押一定数量代币
    
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _gemJoin_: 代币标的的合约地址，如 MCD_JOIN_USDT_A， MCD_JOIN_USDT_B 等
      * _cdp_: 仓位Id
      * _amt_: 抵押的代币数量
      * _transferFrom_: 是否从代币合约获取，一般固定值 true
      * _owner_: 用户对应的proxy地址
      
    * **Note**:
      
      1. 调用此接口需要先给代币合约授权，授权人为proxy地址。 
      
         
    
    
    
    <br>
    
  * > `safeWipe(address manager, address daiJoin, uint cdp, uint wad, address owner)`
    >
    > * 功能：返还一定数量的TAI
    > * 参数：
    >   * _manager_: CDP_MANAGER合约地址, 固定值
    >   * _daiJoin_: TAI稳定币的join合约，固定值：MCD_JOIN_DAI
    >   * _cdp_: 仓位Id
    >   * _wad_: 还的TAI的数量
    >   * _owner_: 用户对应的proxy地址
    >
    > <br>
    
  * `freeETH(address manager, address ethJoin, uint cdp, uint wad)`
    
    * 功能： 主币提现
    * 参数： 
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _ethJoin_: 抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
      * _cdp_: 仓位Id
      * _wad_: 提现主币的数量
    
    <br>
    
  * `freeGem(address manager, address gemJoin, uint cdp, uint amt)`
    
    * 功能： 代币提现
    * 参数： 
      * _manager_: CDP_MANAGER合约地址, 固定值
      * gemJoin: 抵押标的的合约地址，如 MCD_JOIN_USDT_A， MCD_JOIN_USDT_B 等
      * _cdp_: 仓位Id
      * _wad_: 提现代币的数量
    
    <br>
    
  * `wipeAllAndFreeETH(address manager, address ethJoin, address daiJoin, uint cdp, uint wadC)`
    
    * 功能：对于整个金库还贷，提取主币
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _ethJoin_: 抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
      * _daiJoin_: TAI稳定币的join合约，固定值：MCD_JOIN_DAI
      * _cdp_: 仓位Id
      * _wadC_: 需要提取的主币数量
    
    |<br>
    
  * `wipeAllAndFreeGem(address manager, address gemJoin, address daiJoin, uint cdp, uint amtC)`
    * 功能：对于整个金库还贷，提取代币
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _gemJoin_: 抵押标的的合约地址，如 MCD_JOIN_USDT_A， MCD_JOIN_USDT_B 等
      * _daiJoin_: TAI稳定币的join合约，固定值：MCD_JOIN_DAI
      * _cdp_: 仓位Id
      * _amtC_: 需要提取的代币数量

    |<br>

---
* GET_CCDPS(GetCdps.sol): 用来查询用户仓位信息的合约
  * `getCdpsAsc(address manager, address guy) returns (uint[] memory ids, address[] memory urns, bytes32[] memory ilks)`
    * 功能：正序获取指定地址的全部金库信息列表，包括金库Id, 金库地址，标的物
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _guy_: 用户开仓的proxy地址
    * 返回值：
      * _ids_: 金库id列表
      * _urns_: 金库对应的urn地址，用来查询仓位信息
      * _ilks_: 金库的标的物列表

<br>

  * `getCdpsDesc(address manager, address guy) returns (uint[] memory ids, address[] memory urns, bytes32[] memory ilks)`
    * 功能：倒序获取指定地址的全部金库信息列表，包括金库Id, 金库地址，标的物
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _guy_: 用户开仓的proxy地址
    * 返回值：
      * _ids_: 金库id列表
      * _urns_: 金库对应的urn地址，用来查询仓位信息
      * _ilks_: 金库的标的物列表

<br>

  * `getCdpInfo(address manager, uint cdp) returns (uint ink, uint art)`
    * 功能：获取指定金库Id的仓位信息，包括ink(抵押资产)，art(债务)
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _cdp_: 用户开仓的id, 可以从`getCdpsAsc()`获取
    * 返回值：
      * _ink_: 抵押资产数量
      * _art_: 债务资产数量

<br>

  * `getIlkInfo(address manager, bytes32 ilk) external view returns (uint256 Art, uint256 rate, uint256 spot, uint256 line, uint256 dust)`
    * 功能：获取指定标的物信息
    * 参数：
      * _manager_: CDP_MANAGER合约地址, 固定值
      * _ilk_: 抵押物标的名的bytes32编码，如 `bytes32("XT-A")`
    * 返回值：
      * _Art_:  Total Normalised Debt
      * _rate_: Accumulated Rates (精度 10 ** 27)
      * _spot_: Price with Safety Margin
      * _line_: Debt Ceiling
      * _dust_: Urn Debt Floor 

<br>


      | TODO: 添加函数获取具体金库信息，包括抵押，借贷数额
---
## 功能

* **获取用户的proxy合约地址**
![](pics/getProxy.png)


  * 对应API:
    1. `ProxyRegistry.proxies(address owner)`: 获取proxy地址，如果为0，执行build注册新proxy
    2. `ProxyRegistry.build(address owner)`：创建新的proxy

<br>

* **开仓**
  ![](pics/open.png)
  * 对应API：
    1. `proxy.execute(dssProxyActions, abi.encodeWithSignature("open(address,bytes32,address)", address(manager), bytes32("ETH-A"), address(0x123)))`: 执行`open()`操作新创建一个金库

<br>

* **抵押, 提现，返还，借贷**
  ![](pics/LockFreeWipeDraw.png)

  对应API:
  * 抵押： 
    1. `proxy.execute(dssProxyActions, abi.encodeWithSignature("safeLockETH(address,address,uint,address)", address(manager), address(ethJoin), uint(cdp), address(0x123)))`: 抵押主币
  
    2. `proxy.execute(dssProxyActions, abi.encodeWithSignature("safeLockETH(address,address,uint,uint,bool,address)", address(manager), address(gemJoin), uint(cdp), uint(amt), true, address(0x123)))`: 抵押代币 （需要提前approve代币合约）

  * 提现
  
    1. `proxy.execute(dssProxyActions, abi.encodeWithSignature("freeETH(address,address,uint,uint)", address(manager), address(ethJoin), uint(cdp), uint(wad)))`：提现主币
  
    2. `proxy.execute(dssProxyActions, abi.encodeWithSignature("freeGem(address,address,uint,uint)", address(manager), address(gemJoin), uint(cdp), uint(amt)))`：提现代币

  * 返还
    1. `proxy.execute(dssProxyActions, abi.encodeWithSignature("safeWipe(address,address,uint,uint,address)", address(manager), address(daiJoin), uint(cdp), uint(wad), address(0x123)))`：返还TAI

  * 借贷
    1. `proxy.execute(dssProxyActions, abi.encodeWithSignature("draw(address,address,address,uint,uint)", address(manager), address(jug), address(daiJoin), uint(cdp), uint(wad)))`: 借贷TAI

<br>

* **移除金库**
  ![](pics/wipeAll.png)

    对应API：
  * `proxy.execute(dssProxyActions, abi.encodeWithSignature("wipeAllAndFreeETH(address,address,address,uint,uint)", address(manager), address(ethJoin), address(daiJoin), uint(cdp), uint(wadC)))`: 移除主币金库
  
  * `proxy.execute(dssProxyActions, abi.encodeWithSignature("wipeAllAndFreeGem(address,address,address,uint,uint)", address(manager), address(gemJoin), address(daiJoin), uint(cdp), uint(amtC)))`: 移除代币金库

<br>

---
## 基础合约

```json
{
  "PROXY_REGISTRY":"0xAa2579F6287e445559D00C7ca8321FAB20a029FB",
  "PROXY_ACTIONS":"0xe3DbC7fAAd4becE0eE9246255e33b0F5671C1893",
	"CDP_MANAGER":"0x5D0d271153dbEd0a74439B4a51327eB6611E37a1",
	"MCD_JUG":"0x02d991dd14D75faC11A8C3793D35AE3607AC8CEd",
	"MCD_JOIN_DAI":"0x6f22Bf8111f865C352E173aE957CDe0b3eCFAF02",
	"MCD_JOIN_XT_A":"0x857B3F7ed446A2cB38344cfeC608258BAe0c1958",
	"MCD_JOIN_USDT_A":"0x0E29be0d831FBBc8843202f857260b54145c2462",
	"MCD_DAI":"0x6A1f68B809c02C7cE076aeb2298B7d3634432527",
	"USDT":"0x5e5A4BDE74d7DF100305309BFac68cD2c12bbBf1",
	"GET_CCDPS":"0x413D23ED4de0d485A781C0303e094C1AA95f0eff", // 部分功能弃用
	"GET_CDPS_QUERY":"0x4cA0b970948CEDD249ba89deb3416DB482aCBA8B",
}
```



## 界面合约

> 前端用户的仓位的操作主要是通过调用以下合约完成：

### 1.代理管理

#### 注册代理

```solidity
功能：为新用户地址创建proxy。如果传入的地址已经存在则报错。
合约：ProxyRegistry.sol
function build(
	address owner  				// 用户地址
) public returns (
	address payable proxy // proxy地址
){}
```



#### 查询代理

```solidity
功能：查询地址对应的proxy, 对于没有注册过的地址，返回0地址。
合约：ProxyRegistry.sol

function proxies(
	address owner  	// 用户地址
) returns (
	DSProxy					//proxy地址
){}

```

#### 挂载代理

```solidity
功能： 通过PROXY_REGISTRY 合约查询或者创建出来的proxy。每个用户地址对应一个唯一的proxy合约，所有该地址有关仓位（金库）的操作都要通过此合约进行操作
功能： 执行DssProxyAction合约中的仓位操作ABI
合约：	proxy.sol
note: 
	1. 此函数用了ds_note作为modifier, 所以无论对应的代理合约是否调用成功，上链操作都是成功的，并且返回一个Transaction Hash，可用来查询event。
	2. 用户所有的操作都要用此函数，_data包含了调用的abi。确保_data编码正确。
	
function execute(
	address _target,			// DssProxyAction合约地址，应为固定值
	bytes memory _data  	// DssProxyAction合约中 abi encode的hex数据。编码可以用 abi.encodeWithSignature() 实现。
) public auth note payable returns (
	bytes memory response // DssProxyAction合约的调用结果。调用不同的ABI返回值的处理不同
){}
```

<br/>

---

### 2.仓位管理

```
提供了对仓位的所有操作，这个合约不能直接调用，需要通过 `ds_proxy.execute(address _target, bytes memory data)` 的接口进行调用。
```

#### 开仓

```solidity
功能： 执行DssProxyAction合约中的仓位操作ABI
合约：	DssProxyAction.sol
note: 
	1. 此函数用了ds_note作为modifier, 所以无论对应的代理合约是否调用成功，上链操作都是成功的，并且返回一个Transaction Hash，可用来查询event。
	2. 用户所有的操作都要用此函数，_data包含了调用的abi。确保_data编码正确。
	
function open(
	address manager,  // CDP_MANAGER合约地址, 固定值
  bytes32 ilk,			// 抵押物标的名的bytes32编码，如 `bytes32("XT-A")`
  address usr				// 用户对应的proxy地址
) returns (
  uint cdp					// 16进制仓位Id。每个仓位对应唯一ID, 后面对此仓位的操作都需要此Id
  ){}
```



#### 抵押一定数量主币

```solidity
功能：抵押一定数量主币。
合约：	DssProxyAction.sol

function safeLockETH(
	address manager, 	// CDP_MANAGER合约地址, 固定值
	address ethJoin,	// 抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
  uint cdp,					// 仓位Id
  address owner			// 用户对应的proxy地址
  ){}

```

#### 抵押一定数量代币

```solidity
功能：抵押一定数量代币。
合约：	DssProxyAction.sol
Note:1. 调用此接口需要先给代币合约授权，授权人为proxy地址。

function safeLockGem(
  address manager, 		//CDP_MANAGER合约地址, 固定值
  address gemJoin, 		//代币标的的合约地址，如 MCD_JOIN_USDT_A， MCD_JOIN_USDT_B 等
  uint cdp,						// 仓位Id
  uint amt,						// 抵押的代币数量
  bool transferFrom,	//是否从代币合约获取，一般固定值 true
  address owner				//用户对应的proxy地址
){}

```



#### 主币提现

```solidity
功能：主币提现。
合约：	DssProxyAction.sol

function freeETH(
  address manager,	//CDP_MANAGER合约地址, 固定值
  address ethJoin,	//抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
  uint cdp,					//  仓位Id
  uint wad					// 提现主币的数量
){}

```



#### 代币提现

```solidity
功能：代币提现。
合约：	DssProxyAction.sol

function freeGem(
	address manager, 	//CDP_MANAGER合约地址, 固定值
  address gemJoin,	//抵押标的的合约地址，如 MCD_JOIN_USDT_A， MCD_JOIN_USDT_B 等
  uint cdp,					// 仓位Id
  uint amt					// 提现代币的数量
  ){}
```



#### 借贷

```solidity
功能：兑换一定数量TAI。
合约：	DssProxyAction.sol

function draw(
  address manager, 	//CDP_MANAGER合约地址, 固定值
  address jug,			//MCD_JUG合约地址，固定值
  address daiJoin,	//TAI稳定币的join合约，固定值：MCD_JOIN_DAI
  uint cdp, 				//仓位Id
  uint wad					//兑换TAI的数量
){}

```



#### 返还

```solidity
功能：返还一定数量的TAI。
合约：	DssProxyAction.sol

function safeWipe(
  address manager,	//CDP_MANAGER合约地址, 固定值
  address daiJoin,	//TAI稳定币的join合约，固定值：MCD_JOIN_DAI
  uint cdp,					//仓位Id
  uint wad,					//还的TAI的数量
  address owner			//用户对应的proxy地址
){}

```



#### 对于整个金库还贷，提取主币

```solidity
功能：返还一定数量的TAI。
合约：	DssProxyAction.sol

function wipeAllAndFreeETH(
address manager,	// CDP_MANAGER合约地址, 固定值
address ethJoin,	// 抵押标的的合约地址，如 MCD_JOIN_XT_A， MCD_JOIN_XT_B 等
address daiJoin,	// TAI稳定币的join合约，固定值：MCD_JOIN_DAI
uint cdp,					// 仓位Id
uint wadC					// 需要提取的主币数量
){}

```



## 3.获取数据 

数据的单位处理标准：  百分比数据：value/100,	价格(对应U)：value/10^6, 	 数量：value/10^18

### 1.抵押物列表

![image-20220316160036858](./pics/image-20220316160036858.png)

```solidity
// 功能：抵押物列表
// 合约：DssCdpQuery.sol 
function getAllInkInfo() external view returns(
	bytes32[] memory ilks,  // 抵押物列表 [...,bytes32]
  uint256[] memory duty,	// 稳定费
  uint256[] memory rate,	// 清算线 | 抵押率
  uint256[] memory chop,	// 清算罚金
  uint256[] memory line,  // 可用TAI
  uint256[] memory dust   // 最小借贷金额
  ){}
```





### 2.获取用户仓位列表

![image-20220316160102523](./pics/image-20220316160102523.png)

```solidity
// 合约：DssCdpQuery.sol 
// 功能：获取用户的仓位信息
function getCdps(
  address guy,  // 用户开仓的proxy地址
  bool bAsc			// true|升序,false|降序，
) 
external view returns (
  bytes32[] memory ilks,	  // 抵押品类型
  uint256[] memory ids,     // 抵押品id
  address[] memory urns,    // 金库对应的urn地址，用来查询仓位信息
  uint256[] memory prices, 	// 当前价格列表
  uint256[] memory inks, 		// 已抵押
  uint256[] memory arts, 		// 已借贷
  uint256[] memory fees			// 稳定费
){}
```

##### 2.1 获取某个仓位信息

```solidity
// 合约：DssCdpQuery.sol 
// 功能：获取某个仓位的信息
function getCdpInfo(
		uint cdpId  				// 抵押品id
) external view returns (
    bytes32 ilk, 				// 抵押品类型
    uint256 id,					// 抵押品id
    address urn,				// 金库对应的urn地址，用来查询仓位信息
    uint256 price,			// 当前价格列表
    uint256 ink,				// 已抵押
    uint256 art,				// 已借贷
    uint256 fee					// 稳定费
){}
```



##### 2.2 获取某个仓位交易记录

![image-20220317183258000](./pics/image-20220317183258000.png)

```solidity
// TODO:待完成
```





### 3.获取全站信息

![image-20220316160201916](./pics/image-20220316160147096.png)
![image-20220316160201916](./pics/image-20220316161707984.png)

```solidity
 // 功能：全站信息
 // 合约：DssCdpQuery.sol 
 function getSiteInfo(
 
 ) external view 
 
 returns(
 	uint256 totalRate, // 抵押率
 	uint256 totalDai,  // 供给量 和 已借贷数量（全部）
	uint256 totalVat,  // 金库总数
 	uint256 totalVal   // 已抵押价值
 ){
 			
 }
 
```



### 4.获取价格



![image-20220316160201916](./pics/image-20220316160201916.png)

```solidity
// 功能：获取价格
// 合约：DssCdpQuery.sol 
function getIlkPrice(
		bytes32 ilk  // 抵押物标的名的bytes32编码,如 `bytes32("XT-A")`
) external view 
returns (
    uint256 price,  // 价格(含精度)
    uint256 dec,    // 精度 (废弃)
    uint256 rho			// 喂价时间（时间戳）
) {}
```















