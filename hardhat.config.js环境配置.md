* npx hardhat compile 编译
* hardhat.config.js 配置文件
```javascript
require("@nomicfoundation/hardhat-toolbox")
require("dotenv").config()


const SEPOLIA_URL = process.env.SEPOLIA_URL
const PRIVATE_KEY = process.env.PRIVATE_KEY


/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  // defaultNetwork: "hardnat",
  solidity: "0.8.28",
  networks: {
    sepolia: {
      url: SEPOLIA_URL,
      accounts: [PRIVATE_KEY],
    }
  }
};
```

敏感信息加密
* npm install @chainlink/env-enc

设置密码
* npx env-enc set-pw
* npx env-enc set

部署节点
* npx hardhat run scripts/deployFundMe.js --network sepolia

* 在hardhat上对合约进行验证
在etherscan.io上需要注册账户，获得apiKey

```javascript
npx hardhat verify --network sepolia --force 0xD403B074377194f0105a92C398104CC70Ed9f1Ba "100"
[INFO] Sourcify Verification Skipped: Sourcify verification is currently disabled. To enable it, add the following entry to your Hardhat configuration:

sourcify: {
  enabled: true
}

Or set 'enabled' to false to hide this message.

For more information, visit https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-verify#verifying-on-sourcify
hardhat-verify found one or more errors during the verification process:

Etherscan:
A network request failed. This is an error from the block explorer, not Hardhat. Error: 
```




