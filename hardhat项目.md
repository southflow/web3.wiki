> npx hardhat  --> 安装hardhat项目

生成hardhat.config.js
```javascript
require("@nomicfoundation/hardhat-toolbox");

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  solidity: "0.8.28",
};

```
1. 项目结构解析
```javascript
my-hardhat-project/
├── artifacts/          # 编译生成的合约ABI和字节码
├── cache/              # Hardhat的编译缓存（加速重复编译）
├── contracts/          # 存放Solidity智能合约（.sol文件）
├── node_modules/       # 项目依赖的npm包
├── ignition/           # （可选）Hardhat Ignition部署脚本目录
├── test/               # 测试文件（JavaScript/Solidity）
├── hardhat.config.js   # Hardhat配置文件（核心设置）
└── package.json        # 项目依赖和脚本定义
```

2. 关键文件/文件夹详解
artifacts/
作用：存放编译后的合约产物，包括：
ABI（JSON接口）
字节码（bytecode）
部署信息（如ContractName.json）。
注意：此目录内容由Hardhat自动生成，通常不应手动修改。

cache/
作用：缓存编译中间文件，避免重复编译未修改的合约，提升速度。
清理：可删除，下次编译时会重新生成。

contracts/
作用：存放所有Solidity智能合约文件（.sol）。

示例：
```javascript
// contracts/MyToken.sol
pragma solidity ^0.8.0;
contract MyToken {
    // ...
}
```

node_modules/
作用：存储通过npm install安装的依赖包（如@nomicfoundation/hardhat-toolbox）。
注意：无需提交到Git（应在.gitignore中忽略）。

ignition/（可选）
作用：如果使用Hardhat Ignition（部署工具），此目录存放部署脚本。
示例：

```javascript
// ignition/modules/MyToken.js
const { buildModule } = require("@nomicfoundation/hardhat-ignition/modules");
module.exports = buildModule("MyTokenModule", (m) => {
  const myToken = m.contract("MyToken");
  return { myToken };
});
```

test/
作用：存放测试文件，支持JavaScript（如test/myToken-test.js）或Solidity测试。
示例（JavaScript测试）：
```javascript
const { expect } = require("chai");
describe("MyToken", function () {
  it("Should deploy", async function () {
    const MyToken = await ethers.getContractFactory("MyToken");
    const myToken = await MyToken.deploy();
    expect(await myToken.name()).to.equal("MyToken");
  });
});
```

hardhat.config.js
作用：Hardhat的核心配置文件，定义网络、插件、编译器等。

常见配置：
```javascript
require("@nomicfoundation/hardhat-toolbox");
module.exports = {
  solidity: "0.8.20",  // Solidity版本
  networks: {
    localhost: { url: "http://127.0.0.1:8545" },  // 本地开发网络
    sepolia: {
      url: "https://sepolia.infura.io/v3/YOUR_API_KEY",
      accounts: [privateKey]
    }
  }
};
```

package.json
作用：定义项目依赖和脚本命令（如编译、测试）。

示例脚本：
```javascript
{
  "scripts": {
    "compile": "hardhat compile",
    "test": "hardhat test",
    "deploy": "hardhat run scripts/deploy.js --network sepolia"
  }
}
```

```javascript
命令 | 作用
npx hardhat compile | 编译合约（生成artifacts/）
npx hardhat test | 运行测试（test/目录）
npx hardhat node | 启动本地测试节点
npx hardhat run scripts/deploy.js | 运行部署脚本
```

 注意事项
版本兼容性：确保hardhat.config.js中的Solidity版本与合约中的pragma一致。

敏感信息：私钥或API密钥应使用环境变量（如dotenv）管理，避免直接写在配置中。

清理缓存：遇到编译问题时，可删除artifacts/和cache/后重新编译。
