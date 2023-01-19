`Orale.sol`:
```Solidity
pragma solidity ^0.9.1;

contract Oracle {
    struct Data {
        uint date;
        uint payload;
    }
    address public owner;
    mapping(bytes32 => Data) public data;

    constructor(address _owner) {
        owner = _owner;
    }

    // Incoming update data (encoded key, and val) from outside web3-client
    function updateData(bytes32 key, uint payload) external {
        require(msg.sender == owner, 'only owner can update data');
        // updating data map in storage
        data[key] = Data(block.timestamp, payload);
    }

    function getData(bytes32 key) external view returns(uint date, uint payload) {
        // Get Data struct (with data and updated_at time) by key from public map
        return (data[key].date, data[key].payload);
    }
}
```
Every X seconds call `updateData('ETH/USD', 1532.11)` from outside web3-client


`Consumer.sol`:
```Solidity
import './Oracle.sol';

contract Consumer {
    Oracle public oracle;

    constructor(address _oracle) {
        oracle = Oracle(_oracle);
    }

    function getOracleData(string memory key) external returns(uint data) {
        // encode string key from web3-client to bytes for Oracle contract
        bytes32 key = keccak256(abi.encodePacked(key));
        // get data from Oracle and unpack one from Data struct to time (when it updated) and int payload
        (uint timestamp, uint data) = oracle.getData(key);
        // check data freshness 
        require(timestamp >= block.timestamp - 2 minutes, 'data too old. call `web3.oracle.updateData(key, payload)`');
        return data;
    }
}
```


`web3-client.js`:
```js
const CoinGecko = require('coingecko-api');
const Oracle = artifacts.require('Oracle.sol');

const CoinGeckoClient = new CoinGecko();

module.exports = async done => {
    // Get my wallet address
    const [_, updater] = await web3.eth.getAccounts();
    // Get the oracle contract
    const oracle = await Oracle.deployed();

    // get the data from off-chain
    const response = await CoinGeckoClient.coins.fetch('ethereum', {});
    let currentPrice = parseFloat(response.data.market_data.current_price.usd);
    // convert to int cents
    currentPrice = parseInt(currentPrice * 100);

    await oracle.updateData(
        web3.utils.soliditySha3('ETH/USD'),
        currentPrice,
        {from: updater}
    );
    console.log(`new price for ETH/USD ${currentPrice} updated on-chain`);

    done();
}
```