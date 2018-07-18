1. Install Nodejs. Make sure you're running at least version 8.0.0 of Node JS. 
2. Create new directory
3. Create a node project npm init
4. Create sub-folder "contracts" and create your smart contract [name_of_contract].sol
5. Install solidity compiler "npm install --save solc"
6. Create file "compile.js"
7. Compile smart contract "node compile.js"
8. Install mocha, ganache and web3 --> "npm install --save mocha ganache-cli web3@1.0.0-beta.26 "
9. Create sub-folder "test" and create file "community-factory-test.js"
10. Cambiar en package.json el script 

`"scripts": { `

    `"test": "mocha" `

  `}`
11. Execute test "npm run test "
12. Create "deploy.js"
13. Install "npm install --save truffle-hdwallet-provider"
14. Execute "deploy.js" 